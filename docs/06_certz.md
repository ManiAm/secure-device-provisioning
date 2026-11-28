# CertZ — Certificate Management

## What Is CertZ?

[CertZ](https://github.com/openconfig/gnsi/tree/main/certz) is the gNSI (gRPC Network Security Interface) service responsible for managing TLS certificates on network devices. It handles the rotation of production mTLS certificates, CA trust bundles, and certificate revocation lists (CRLs) — all through a transactional gRPC API that rolls back automatically on failure.

CertZ takes over **after** the device has been bootstrapped (BootZ), enrolled (EnrollZ), and attested (AttestZ). Once a device passes attestation, CertZ is the service used to issue its **first** production mTLS certificate — and to rotate that certificate before it expires, for every certificate lifecycle event thereafter.

<img src="../pics/certz.png" alt="segment" width="900">


## How CertZ Fits in the Lifecycle

CertZ runs in **Phase 3 — Ongoing Operations**, after the device is production-ready:

```
  ┌──────────────┐
  │     OVGS     │  Ownership voucher retrieval
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │    BootZ     │  Secure bootstrapping
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │   EnrollZ    │  TPM certificate enrollment
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │   AttestZ    │  Boot state verification
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │    CertZ     │  ◄── You are here
  └──────────────┘
```

While OVGS, BootZ, EnrollZ, and AttestZ each run once (or periodically, for AttestZ), CertZ runs **continuously** throughout the device's operational life — every time a certificate approaches expiry or needs to be replaced.


## What CertZ Manages

CertZ organizes credentials into **SSL profiles**. Each profile is a self-contained bundle:

| Component | What it contains |
|-----------|-----------------|
| **Certificate** | The device's TLS certificate and its private key |
| **Trust bundle** | The CA certificate chain used to validate peer certificates (for mTLS) |
| **CRL bundle** | Certificate Revocation Lists — certificates that have been revoked and should be rejected |
| **Authentication policy** | Rules governing how the device authenticates connecting clients |

Every device has at least one SSL profile — the `system_default_profile` — created during BootZ and used by all gRPC management services (gNMI for telemetry, gNOI for operations, gNSI for security). Additional profiles can be created for other services that need separate certificates.

> **Note:** Changing any element in an SSL profile affects **all services** using that profile simultaneously. If a gNMI server and a gNOI server share the same profile, rotating the certificate updates both at once.


## The Rotation Workflow

CertZ uses a single bidirectional streaming RPC — `Rotate` — that follows a **transactional** pattern: changes are staged, optionally tested, and then either committed or rolled back.

### Case 1: Target Generates the CSR (Certificate Signing Request)

This is the preferred flow — the device generates its own key pair so the private key never leaves the device:

```
  Operator (gRPC client)                 Device (gRPC server)
       │                                        │
       │── Rotate stream begin ────────────────►│
       │                                        │
       │── GenerateCSRRequest ─────────────────►│
       │◄── GenerateCSRResponse (CSR) ──────────│
       │                                        │
       │  Operator CA signs the CSR             │
       │                                        │
       │── UploadRequest ──────────────────────►│
       │   (signed cert, trust bundle,          │
       │    CRL bundle, auth policy)            │
       │◄── UploadResponse ─────────────────────│
       │                                        │
       │  (optional: test the new cert)         │
       │                                        │
       │── FinalizeRequest ────────────────────►│
       │   (commit the rotation)                │
```

### Case 2: Client Provides the Certificate and Key

When the operator generates the key pair externally (e.g., from an [HSM](https://github.com/ManiAm/HSM)):

```
  Operator (gRPC client)                 Device (gRPC server)
       │                                        │
       │── Rotate stream begin ────────────────►│
       │                                        │
       │── UploadRequest ──────────────────────►│
       │   (signed cert + private key,          │
       │    trust bundle, CRL bundle)           │
       │◄── UploadResponse ─────────────────────│
       │                                        │
       │  (optional: test the new cert)         │
       │                                        │
       │── FinalizeRequest ────────────────────►│
```

### Transactional Safety

The rotation is **atomic**: if the gRPC stream breaks at any point before `FinalizeRequest`, the device rolls back to its previous certificates. This prevents a failed rotation from leaving the device in an unreachable state — a critical property for devices that may be hundreds of miles from the nearest operator.

The optional test step between upload and finalize allows the operator to verify the new certificate works (e.g., establish a new connection using it) before committing.

> **Constraint:** Only one `Rotate` RPC may be in progress at a time per device. A second concurrent rotation is rejected with an error.


## gRPC RPCs

CertZ is hosted on the **device** (port 9339, alongside EnrollZ, AttestZ, gNMI, and gNOI). The operator's certificate management service is the gRPC client.

| RPC | Type | Purpose |
|-----|------|---------|
| `Rotate` | Bidirectional streaming | Rotate a certificate, trust bundle, CRL bundle, or authentication policy within an SSL profile |
| `AddProfile` | Unary | Create a new (empty) SSL profile — must be populated via `Rotate` before use |
| `DeleteProfile` | Unary | Remove an SSL profile (the `system_default_profile` cannot be deleted) |
| `GetProfileList` | Unary | List all SSL profile IDs on the device |
| `CanGenerateCSR` | Unary | Check whether the device can generate a CSR with given parameters (key type, size, etc.) |

See the [CertZ protobuf definition](https://github.com/openconfig/gnsi/blob/main/certz/certz.proto) for the full API.


## CertZ vs. EnrollZ

Both services deal with certificates on the device, but they serve different purposes:

| | EnrollZ | CertZ |
|---|---------|-------|
| **When** | Once, during initial turn-up | Ongoing, throughout the device's life |
| **What it replaces** | Vendor-issued IAK/IDevID certificates → operator-issued oIAK/oIDevID | Production mTLS certificates → renewed mTLS certificates |
| **Which keys** | TPM-resident IAK and IDevID keys (same keys, new certs) | Production TLS keys (may generate new key pairs on each rotation) |
| **Why** | Establish operator control over device identity | Keep production certificates valid and up to date |
| **Defined in** | `openconfig/attestz` | `openconfig/gnsi` (CertZ is part of the gNSI family) |

EnrollZ establishes the operator's trust anchor. CertZ maintains it.


## Gating on Attestation

Certificate rotation can be **gated on successful attestation**. Before issuing a renewed mTLS certificate, the operator can require the device to pass an AttestZ check — confirming it is still running the expected software. If a device has been tampered with since its last attestation, it fails the check and does not receive new certificates. When the existing certificates expire, the device is effectively isolated from the network.

This creates a continuous security loop:

```
  AttestZ (verify boot state)
       │
       ▼  pass
  CertZ (issue/rotate mTLS cert)
       │
       ▼  cert nearing expiry
  AttestZ (re-verify before renewal)
       │
       ▼  pass
  CertZ (rotate cert)
       ...
```


## References

- [CertZ protobuf definition](https://github.com/openconfig/gnsi/blob/main/certz/certz.proto) — the full gRPC API and message definitions
- [gNSI repository](https://github.com/openconfig/gnsi) — the umbrella project for all gRPC Network Security Interface services
- [Nokia SR Linux gNSI documentation](https://documentation.nokia.com/srlinux/26-7/books/system-mgmt/gnsi.html) — a vendor implementation of CertZ and other gNSI services
- [Cisco IOS XR CertZ walkthrough](https://xrdocs.io/programmability/blogs/gnsi-certz-tls-certificate-lifecycle-on-cisco-ios-xr) — a step-by-step guide to CertZ on Cisco routers

---

[← Previous: AttestZ](05_attestz.md) · [Next: Vendor Support →](07_vendor_support.md)
