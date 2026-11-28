# AttestZ — Remote Attestation

## What Is Attestation?

After a device has been bootstrapped ([BootZ](03_bootz.md)) and its TPM identity enrolled ([EnrollZ](04_enrollz.md)), one question remains: **did the device actually boot the software the operator intended?**

A compromised device can say "I booted the correct OS" — but can it *prove* it? Attestation is the cryptographic answer. The device's TPM produces a **signed statement of what actually booted**, and the operator's AttestZ service verifies it against expected values. If the statement does not match, the device is not trusted with production traffic.

This relies on two TPM concepts — **Measured Boot** and **Remote Attestation** — both covered in detail in the [TPM project](https://github.com/ManiAm/TPM):

- **[Measured Boot](https://github.com/ManiAm/TPM/blob/master/docs/02-TPM-internals.md#measured-boot)** — During each boot, the firmware extends TPM Platform Configuration Registers (PCRs) with hashes of each boot component. The final PCR values are a cryptographic summary of everything that booted, in order. You cannot fake a final value without knowing the exact sequence of components that produced it.

- **[Remote Attestation](https://github.com/ManiAm/TPM/blob/master/docs/02-TPM-internals.md#remote-attestation)** — The TPM can produce a **PCR quote**: a signed statement of the current PCR values, bound to a nonce to prevent replay. The quote is signed by the IAK private key (the attestation key that never leaves the TPM). A remote verifier checks the signature, confirms the nonce, and compares the PCR values against expected values.

> **What to attest:** The OpenConfig specification recommends attesting the **static boot process** from the first instruction through the root filesystem (rootfs), excluding runtime data. The guiding question is: "Does changing X on the device change the fundamental boot posture?" If yes, attest it. If no (e.g., routing configuration, interface counters), do not.


## How AttestZ Fits in the Lifecycle

AttestZ is the **final gate** before a device enters production.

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
  │   AttestZ    │  ◄── You are here
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │    CertZ     │  Certificate management
  └──────┬───────┘
         ▼
  Production ready
```


## Why Attestation Matters

BootZ delivers the correct image. Secure Boot prevents unauthorized images from executing. So why is attestation still needed?

| Scenario | BootZ | Secure Boot | AttestZ |
|----------|-------|-------------|---------|
| **Firmware was replaced after provisioning** | Cannot detect — BootZ runs only at initial turn-up | Prevents execution if keys are intact, but cannot report status remotely | Detects the change — PCR values will not match expected values |
| **Secure Boot policy was weakened** | Does not monitor Secure Boot configuration | Cannot self-report its own compromise | Detects policy changes — Secure Boot policy is measured into PCR 7 |
| **Bootloader was modified** | Delivered the correct bootloader, but cannot verify it persisted | Rejects if signature is invalid | Detects via bootloader measurement in PCR 4 |
| **OS image was swapped after boot** | No ongoing verification | No ongoing verification | Detects if re-attestation is performed |
| **Device was physically replaced with a rogue device** | Cannot detect after initial turn-up | Operates on whatever hardware is present | The rogue device lacks the enrolled oIAK — attestation fails |

Attestation provides **ongoing, remote verification** — not just at initial provisioning, but throughout the device's operational life.


## The Attestation Workflow

### Precomputation: Expected PCR Values

Before attestation can happen, the operator needs to know what the **correct** PCR values should be for a given device model and software version. The OpenConfig specification uses an **offline precomputation** approach:

1. The device vendor provides expected final PCR values for each software release, delivered via a secure mechanism (API or included in the firmware bundle).
2. The operator ingests these values into an internal database when qualifying a new software version.
3. During attestation, the AttestZ service compares the device's reported PCR values against the precomputed expected values in the database.

This approach is efficient because the expected PCR values are computed **once per software version**, not recomputed on every attestation. For a fleet of thousands of devices running the same software version, the expected values are identical.

```
Vendor builds OS v2.1
        │
        ├── Expected PCR values for model X, OS v2.1
        │
        ▼
Operator ingests expected values into AttestZ database
        │
        ▼
Attestation: compare device PCR values against database
```

> **Alternative approach (not used by OpenConfig):** Recompute expected PCR values from the device's boot log on every attestation. This aligns with the TCG specification and the IETF ChaRRA (Challenge-Response Remote Attestation) draft, but is more complex and computationally expensive at scale.


### Attestation Steps

The attestation workflow runs on the operator's **AttestZ service**, which connects to the device as a gRPC client:

```
  AttestZ Service                        Device (gRPC server)
       │                                        │
       │── Attest(control_card, nonce) ────────►│
       │                                        │
       │                                        │  TPM2_Quote(IAK, PCRs, nonce)
       │                                        │
       │◄── oIAK cert                   ────────│
       │    PCR values                          │
       │    PCR quote + signature               │
       │    (optional: oIDevID cert             │
       │     for standby card)                  │
       │                                        │
       │  1. Verify oIAK cert against           │
       │     operator CA trust bundle           │
       │  2. Check oIAK cert is not revoked     │
       │  3. Verify serial number in oIAK       │
       │     matches oIDevID cert               │
       │  4. Verify PCR quote signature         │
       │     using oIAK public key              │
       │  5. Recompute PCR digest,              │
       │     match against quote                │
       │  6. Compare observed PCR values        │
       │     against expected values in DB      │
       │                                        │
       │  Record attestation result             │
       │  Repeat for standby control card       │
```

**Step by step:**

1. The device serves gRPC attestation endpoints on port 9339. At this point, the device has completed BootZ and EnrollZ — it has the correct OS, operator-issued certificates, and is using oIDevID for TLS.

2. The AttestZ service calls the device's `Attest` RPC for a specific control card, providing a random **nonce**.

3. The device asks its TPM to produce a quote: `TPM2_Quote` signs the selected PCR values and the nonce with the IAK private key.

4. The device returns:
   - The **oIAK certificate** (issued during EnrollZ)
   - The **observed PCR values** (the final values in each PCR after boot)
   - The **PCR quote** structure and its **signature** (signed by IAK)
   - Optionally, the oIDevID certificate for the standby control card

5. The AttestZ service verifies the **oIAK certificate** against the operator's CA trust bundle and checks it is not revoked.

6. The AttestZ service verifies the **PCR quote signature** using the public key from the oIAK certificate. This proves the quote was produced by the TPM that holds the IAK private key.

7. The AttestZ service **recomputes the PCR digest** from the returned PCR values and verifies it matches the digest in the quote structure. This confirms the PCR values in the response are the same ones the TPM signed.

8. The AttestZ service **compares the observed PCR values** against the expected values in its database (precomputed for this device model and software version).

9. If all checks pass, the device is **attested** — the operator has cryptographic proof that it booted the expected software. The result is recorded.

10. The workflow repeats for the standby control card if one is present.


## gRPC RPCs

AttestZ defines one primary RPC, hosted on the **device**:

| RPC | Request | Response | Purpose |
|-----|---------|----------|---------|
| `Attest` | Control card identifier + nonce + hash algorithm | oIAK cert + PCR values + PCR quote + signature | Request a TPM attestation quote for a specific control card |


## After Attestation: Production Certificates

Attestation is the **gate** to production. Only after successful attestation does the operator issue production [mTLS](https://en.wikipedia.org/wiki/Mutual_authentication#mTLS) (mutual TLS) certificates to the device — these are the certificates both sides use to authenticate each other in production traffic:

```
  Attestation succeeds
         │
         ▼
  AttestZ service asks device for a TLS CSR
  (Certificate Signing Request)
         │
         ▼
  Operator CA issues production mTLS certificate
         │
         ▼
  Device installs mTLS cert via CertZ service
         │
         ▼
  Device is now fully trusted and production-ready
```

This ensures that **only devices that have been verified as genuine, correctly enrolled, and running expected software** receive the credentials needed to participate in the production network. If a device fails attestation, it does not receive production certificates and is flagged for investigation.

> **Note:** The production TLS private key is generated on the device itself — the private key never leaves the control card. Future enhancements may seal the private key to the TPM state, so the credential is only accessible when the device has the expected PCR values.


## Ongoing Attestation

Attestation is not a one-time event. The operator should **periodically re-attest** devices to detect changes that occur after initial provisioning:

- **Software updates** change PCR values. After a planned update, the operator updates the expected values in the database and re-attests.
- **Unauthorized changes** (modified bootloader, weakened Secure Boot policy) also change PCR values. Re-attestation detects them.
- **Certificate rotation** can be gated on successful attestation — the device must re-attest before receiving renewed mTLS certificates.


## RMA Scenario

When a control card fails and is replaced (Return Merchandise Authorization), the new card has not been enrolled or attested. The workflow:

1. The active control card detects the new standby card.
2. The active card performs an **authentication handshake** with the new card using its IDevID key pair — proving the new card has a genuine TPM.
3. The active card notifies the operator's infrastructure.
4. The operator runs EnrollZ for the new card (issuing oIAK and oIDevID certificates).
5. The operator runs AttestZ for the new card (verifying its boot state).
6. On successful attestation, the operator issues a production mTLS certificate to the new card.

The active card continues serving production traffic throughout this process — there is no service disruption.


## References

- [OpenConfig AttestZ/EnrollZ specification](https://github.com/openconfig/attestz) — protocol design, workflow diagrams, and protobuf definitions
- [OpenConfig BootZ specification](https://github.com/openconfig/bootz) — bootstrap protocol, server implementation, and protobuf definitions
- [OpenConfig OVGS](https://github.com/openconfig/ovgs) — Ownership Voucher gRPC Service
- [OCP WAN Router Security](https://www.opencompute.org/documents/ocp-wan-router-security-2025-final-pdf/) — base specification (v0.3.0, September 2025) covering the end-to-end secure turn-up process
- [RFC 8572 — Secure Zero Touch Provisioning (sZTP)](https://datatracker.ietf.org/doc/html/rfc8572) — the IETF standard that BootZ builds upon
- [RFC 8366 — Ownership Voucher](https://datatracker.ietf.org/doc/html/rfc8366) — the artifact format used to prove device ownership
- [TCG TPM 2.0 Library Specification](https://trustedcomputinggroup.org/resource/tpm-library-specification/) — the TPM standard that defines EK, IAK, IDevID, PCRs, and attestation quotes
- [IEEE 802.1AR — Secure Device Identity](https://standards.ieee.org/ieee/802.1AR/10745/) — the standard for hardware-bound device identity certificates (IDevID)
- [Nokia SR Linux gNSI documentation](https://documentation.nokia.com/srlinux/26-7/books/system-mgmt/gnsi.html) — a vendor implementation of EnrollZ, AttestZ, CertZ, and other gNSI services

---

[← Previous: EnrollZ](04_enrollz.md) · [Next: CertZ →](06_certz.md)
