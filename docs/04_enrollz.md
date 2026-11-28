# EnrollZ — TPM Identity Enrollment

## What Is Enrollment?

As covered in the [Overview](01_overview.md#the-role-of-the-tpm), every device ships from the factory with DevID and AK key pairs in its TPM, each with a certificate signed by the equipment vendor's CA. These vendor-signed certificates prove the device is genuine, but they create an ongoing dependency on the vendor's CA infrastructure. Every time the operator wants to verify the device's identity or attest its boot state, the operator's systems must trust and validate against the vendor's certificate chain.

**Enrollment** is the process of transitioning from vendor-issued certificates to operator-issued certificates — called **oIAK** and **oIDevID** — signed by the operator's own CA. The underlying TPM key pairs do not change; only the certificates wrapping the public keys are replaced. After enrollment, the operator has full control over certificate structure, expiration, and revocation — without depending on the vendor's CA for ongoing operations.

<img src="../pics/enrollz-cert.png" alt="segment" width="850">

> **Key point:** The private keys never leave the TPM. Enrollment replaces only the certificates — the signed wrappers around the public keys. The operator CA issues new certificates for the same public keys that were already proven to reside in the TPM.


## How EnrollZ Fits in the Lifecycle

EnrollZ runs immediately after BootZ. The device is bootstrapped and serving gRPC endpoints — now the operator replaces the vendor's certificates with its own:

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
  │   EnrollZ    │  ◄── You are here
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │   AttestZ    │  Boot state verification
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │    CertZ     │  Certificate management
  └──────┬───────┘
         ▼
  Production ready
```


## Why Enrollment Matters

Without enrollment, the operator depends on the vendor's CA for every attestation and TLS authentication event. This creates several problems:

| Problem | Impact |
|---------|--------|
| **Vendor CA dependency** | If the vendor's CA is unreachable, misconfigured, or its certificates expire, the operator cannot verify device identity. |
| **No revocation control** | The operator cannot revoke a compromised device's identity — only the vendor can revoke vendor-signed certificates. |
| **No policy control** | Certificate structure, validity period, and extensions are defined by the vendor, not the operator. |
| **Multi-vendor complexity** | Each vendor has its own CA hierarchy. The operator must maintain trust bundles for every vendor in the fleet. |

After enrollment, all device identity verification uses the operator's own CA trust chain — a single, controlled hierarchy regardless of which vendor manufactured the device.


## Certificate Types

The enrollment workflow involves several certificate types. This table shows who issues each certificate and what it is used for:

| Certificate | Based on key | Issued by | Purpose |
|------------|-------------|----------|---------|
| **EK cert** | EK public key | TPM manufacturer | Proves the TPM is genuine hardware |
| **IAK cert** | IAK public key | Device vendor CA | Proves the device is genuine; used to verify attestation quotes |
| **IDevID cert** | IDevID public key | Device vendor CA | Device TLS identity per IEEE 802.1AR |
| **oIAK cert** | IAK public key (same key) | Operator CA | Operator-controlled attestation identity; replaces IAK cert for ongoing use |
| **oIDevID cert** | IDevID public key (same key) | Operator CA | Operator-controlled TLS identity; replaces IDevID cert for ongoing use |

> **Note:** The TCG specification also defines **LAK** (Local Attestation Key) and **LDevID** (Local Device Identity) certificates, which use *newly generated* key pairs instead of reusing the original IAK/IDevID keys. The OpenConfig specification chose the oIAK/oIDevID approach (same keys, new certificates) because network device identity should be explicit and traceable — unlike user-facing scenarios where privacy might favor new keys. For the standard OpenConfig workflow, only oIAK and oIDevID are relevant.


## Enrollment Flows

The OpenConfig specification defines two enrollment flows, depending on what the vendor has provisioned on the device.

### Flow 1: Vendor-Issued Certificates

This is the primary flow, used when the device ships with valid IAK and IDevID certificates signed by the vendor's CA. It is simpler because the vendor has already proven that the IAK and IDevID keys reside in the TPM — the operator just needs to verify the vendor's certificates and re-sign the same public keys.

**Prerequisites:**

- The device has IAK and IDevID certificates signed by the vendor CA.
- The operator has the vendor's CA trust bundle (obtained in advance from the vendor).
- The BootZ workflow has completed — the device is serving gRPC endpoints on port 9339.

**Workflow:**

```
  EnrollZ Service                        Device (gRPC server)
       │                                        │
       │── GetIakCert(control_card) ───────────►│
       │◄── IAK cert + IDevID cert ─────────────│
       │                                        │
       │  Verify IAK cert against vendor CA     │
       │  Verify IDevID cert against vendor CA  │
       │  Verify serial numbers match           │
       │  Verify identity fields match          │
       │                                        │
       │  Ask operator CA to issue oIAK + oIDevID
       │  (same public keys, new certificates)  │
       │                                        │
       │── RotateOIakCert(oIAK, oIDevID) ──────►│
       │                                        │  Verify oIAK public key
       │                                        │    matches IAK public key
       │                                        │  Verify oIDevID public key
       │                                        │    matches IDevID public key
       │                                        │  Store in non-volatile memory
       │◄── Success ────────────────────────────│
       │                                        │
       │  Device updates its TLS profile to use │
       │  oIDevID cert for all future gRPC      │
```

**Step by step:**

1. The BootZ workflow completes. The device starts serving gRPC endpoints (including EnrollZ) on port 9339, using its vendor-issued IDevID certificate for TLS.

2. The EnrollZ service calls `GetIakCert` on the device for a specific control card. The device returns the IAK and IDevID certificates.

3. The EnrollZ service verifies both certificates against the vendor's CA trust bundle. It confirms that the control card serial number in both certificates matches and that the identity fields match the expected values from the ownership voucher.

4. The EnrollZ service sends the IAK and IDevID public keys to the operator's CA, which issues **oIAK** and **oIDevID** certificates for the same public keys.

5. The EnrollZ service calls `RotateOIakCert` on the device, providing the new oIAK and oIDevID certificates.

6. The device verifies that the public keys in the new certificates match its existing IAK and IDevID keys. If they match, it stores the owner certificates in non-volatile memory.

7. The device updates its TLS profile to use the oIDevID certificate for all subsequent gRPC connections. The oIAK certificate will be presented during AttestZ.

8. If the device has a second control card, the EnrollZ service repeats the workflow for it. The active control card proxies RPCs to the standby card internally.


### Flow 2: HMAC Challenge (No Vendor Certificates)

This flow is used when the device does **not** ship with vendor-issued IAK/IDevID certificates — for example, when the vendor does not perform TPM enrollment during manufacturing. Because no vendor certificates exist, trust must be established from scratch, starting from the TPM's Endorsement Key (EK).

**Prerequisites:**

- The operator has the EK public key for the device (obtained from [OVGS](02_ovgs.md)).
- The BootZ workflow has completed.

**Workflow (simplified):**

```
  EnrollZ Service                        Device (gRPC server)
       │                                        │
       │── GetControlCardVendorID ─────────────►│
       │◄── control card serial number ─────────│
       │                                        │
       │  Look up EK public key in Root of Trust│
       │    (RoT) database                      │
       │  Create HMAC key, wrap it to EK pub    │
       │                                        │
       │── Challenge(wrapped HMAC key) ────────►│
       │                                        │  Import HMAC key using EK
       │                                        │  Create IAK key pair (if needed)
       │                                        │  TPM2_Certify IAK with HMAC key
       │◄── IAK public key + certification ─────│
       │                                        │
       │  Verify HMAC signature                 │
       │  Verify IAK is genuine TPM-resident    │
       │                                        │
       │── GetIdevidCsr(key template) ─────────►│
       │◄── IDevID CSR (cert request)           │
       │    + certification ────────────────────│
       │                                        │
       │  Verify IDevID is genuine TPM-resident │
       │                                        │
       │  Issue oIAK + oIDevID certs            │
       │── RotateOIakCert(oIAK, oIDevID) ──────►│
       │◄── Success ────────────────────────────│
```

The key idea is **proof of possession**: the EnrollZ service creates a secret ([HMAC](https://en.wikipedia.org/wiki/HMAC) key — a symmetric key for message authentication) and encrypts it to the device's EK public key. Only a device with the genuine EK private key can decrypt it. The device then uses the decrypted HMAC key to certify its IAK — proving the IAK lives in the same TPM as the EK.

This flow is more complex but removes the dependency on the vendor performing TPM enrollment at the factory.


## gRPC RPCs

EnrollZ defines two RPCs, hosted on the **device** (the device is the gRPC server, the operator's EnrollZ service is the client):

| RPC | Request | Response | Purpose |
|-----|---------|----------|---------|
| `GetIakCert` | Control card identifier | IAK cert + IDevID cert | Retrieve the vendor-issued certificates for a specific control card |
| `RotateOIakCert` | oIAK cert + oIDevID cert + (optional) SSL profile ID | Success/failure | Install operator-issued certificates and update the TLS profile |

The HMAC challenge flow adds additional RPCs (`GetControlCardVendorID`, `Challenge`, `GetIdevidCsr`) for establishing trust without vendor certificates.


## Cryptographic Requirements

The [TCG specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) mandates minimum algorithm support for TPM keys and operations. The OpenConfig specification requires the following for all TPM-related keys and measurements across the stack (enrollment, attestation, and certificate management):

| Component | Minimum requirement | Preferred |
|-----------|-------------------|-----------|
| EK, IAK, IDevID key pairs | ECC P-384 | ECC P-521 |
| PCR hash bank | SHA-384 | SHA-512 |
| PCR quote digest | SHA-384 | SHA-512 |
| Vendor CA signing keys | ECC P-384 | ECC P-521 |


## After Enrollment

Once enrollment completes:

- The device uses **oIDevID** as its TLS identity for all gRPC services (EnrollZ, AttestZ, CertZ, gNMI, gNOI).
- The **oIAK** certificate is presented during AttestZ to authenticate PCR quotes.
- The operator's systems no longer need the vendor's CA trust bundle for routine operations — all verification uses the operator's own CA chain.
- The enrollment state persists across reboots — the owner certificates are stored in the TPM's non-volatile memory.

The device is now ready for [attestation](05_attestz.md).

---

[← Previous: BootZ](03_bootz.md) · [Next: AttestZ →](05_attestz.md)
