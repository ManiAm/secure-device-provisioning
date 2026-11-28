# OVGS — Ownership Voucher gRPC Service

## What Is OVGS?

[OVGS](https://github.com/openconfig/ovgs) is a gRPC service operated by the equipment vendor (e.g., Cisco, Arista, Nokia) that lets network operators (e.g., Google, Microsoft, Meta) retrieve **ownership vouchers** and **TPM Endorsement Key (EK)** data for the devices they have purchased. It is the first protocol the operator interacts with — before the device is even powered on at the deployment site.

An ownership voucher is an artifact defined by [RFC 8366](https://datatracker.ietf.org/doc/html/rfc8366) that cryptographically binds a device's serial number to its TPM identity. Think of it as a receipt from the manufacturer: it proves that a specific device, with a specific TPM, was sold to a specific operator. Without it, the operator has no trustworthy way to verify a device's identity during bootstrapping.

<img src="../pics/ovgs-server.png" alt="OVGS server architecture" width="700">


## How OVGS Fits in the Lifecycle

OVGS runs in **Phase 1 — Before Device Install**, before any other protocol:

```
  ┌──────────────┐
  │     OVGS     │  ◄── You are here
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │    BootZ     │  Secure bootstrapping (uses the voucher)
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
  │    CertZ     │  Certificate management
  └──────┬───────┘
         ▼
  Production ready
```

The ownership voucher retrieved from OVGS is consumed by [BootZ](03_bootz.md): the BootZ server uses it to verify the device's identity and to sign the bootstrap response. Without the voucher, the BootZ server has no way to distinguish a genuine device from a rogue one.


## The OVGS API

OVGS exposes a gRPC API for retrieving ownership vouchers and managing device inventory. The two RPCs central to the secure turn-up workflow are:

| RPC | Request | Response | Purpose |
|-----|---------|----------|---------|
| `GetOwnershipVoucher` | Component (IEN + serial) + cert ID + lifetime | Signed voucher (CMS) + EK data | Retrieve an ownership voucher for a single device |
| `GetOwnershipVouchers` | List of components + cert ID + lifetime | List of vouchers + EK data | Batch retrieval for multiple devices |

Each response contains two key artifacts:

| Artifact | Format | What it contains |
|----------|--------|-----------------|
| **Ownership voucher** | Binary CMS ([RFC 5652](https://datatracker.ietf.org/doc/html/rfc5652)) | A signed artifact linking the device's serial number to the operator's identity — the vendor's attestation that this device was sold to this operator |
| **TPM info** | `TpmInfo` protobuf | The TPM's public endorsement key (EK) or EK certificate — allows the operator to verify the device's TPM is genuine |

Additional RPCs handle organizational management — creating groups, assigning serial numbers to groups, managing user roles, and uploading Pinned Domain Certificates. These are administrative operations typically performed once during initial setup. See the [OVGS protobuf definition](https://github.com/openconfig/ovgs/blob/main/ovgs.proto) for the full API.


## The OVGS Workflow

**Step 1 — Vendor populates OVGS with device inventory**

When the vendor manufactures a device or fulfills a purchase order, the device's serial number, model, MAC address, and EK public key are registered in the OVGS server. Serial numbers are organized into **groups** — hierarchical containers that map to customer organizations and can be delegated to sub-teams.

**Step 2 — Operator authenticates to the vendor's OVGS server**

The operator uses a user account or a **service account** (for programmatic access from automation systems like the BootZ server) to authenticate. OVGS supports role-based access control:

| Role | Permissions |
|------|------------|
| **Admin** | Full read/write — manage groups, users, certificates, and serial numbers |
| **Assigner** | Read all, write certificates and serial number assignments |
| **Requestor** | Read-only — retrieve vouchers, serial info, and certificates |

**Step 3 — Operator uploads a Pinned Domain Certificate (PDC)**

Before requesting vouchers, the operator registers a **Pinned Domain Certificate** — the operator's own certificate that will be embedded in the voucher. This is what allows the device to later verify that the BootZ server is the legitimate owner.

**Step 4 — Operator requests ownership vouchers**

The operator calls `GetOwnershipVoucher` (for a single device) or `GetOwnershipVouchers` (for a batch), providing:

| Parameter | Purpose |
|-----------|---------|
| `component` | Identifies the device — vendor's IANA Enterprise Number (IEN) + serial number |
| `cert_id` | Which Pinned Domain Certificate to embed in the voucher |
| `lifetime` | How long the voucher should be valid (must not exceed the PDC's expiry) |

The OVGS server returns the signed voucher and the device's EK data (as described in the [API section above](#the-ovgs-api)).

**Step 5 — Operator stores vouchers for BootZ**

The operator ingests the vouchers and EK public keys into its BootZ server. When the device later connects during bootstrapping, the BootZ server can verify the device and sign the response.


## Key Differences from Other Protocols

| | OVGS | BootZ, EnrollZ, AttestZ |
|---|------|------------------------|
| **Operated by** | Equipment vendor | Network operator |
| **When** | Before device install (offline) | During and after device install |
| **Device involvement** | None — the device is still in a box | Device is an active participant |
| **Transport** | gRPC from operator to vendor's cloud | gRPC between operator infrastructure and device |
| **Frequency** | Once per device (at procurement or RMA) | BootZ once at install; EnrollZ once; AttestZ ongoing |

OVGS is the only protocol in the stack where the device is not involved at all — it is a conversation between the operator and the vendor, establishing the trust foundation that all subsequent protocols depend on. The device is now ready to be shipped, racked, and powered on. The next step is [BootZ](03_bootz.md).

---

[← Previous: Overview](01_overview.md) · [Next: BootZ →](03_bootz.md)
