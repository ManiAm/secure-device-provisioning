# Vendor and OS Support

## The Complete Chain of Trust

The previous documents covered each protocol individually. Here is how they connect — a single chain of trust from hardware manufacturing to production traffic:

```
TPM manufacturer
  └── EK certificate proves genuine TPM hardware
         │
Device vendor
  └── IAK + IDevID certificates prove genuine device
         │
BootZ
  └── Delivers authorized OS and configuration
         │
EnrollZ
  └── Operator CA issues oIAK + oIDevID certificates
      (operator now controls device identity)
         │
Secure Boot
  └── Firmware verifies OS image signature at every boot
         │
AttestZ
  └── TPM quote proves what actually booted
      (operator has cryptographic proof)
         │
Production mTLS certificate issuance
  └── Device is fully trusted and joins the production network
```

Each link in this chain relies on the one before it. Remove any link and the assurance degrades:

| Missing link | Consequence |
|-------------|-------------|
| No TPM | No hardware-rooted identity — device identity is spoofable |
| No BootZ | No secure image delivery — a man-in-the-middle can substitute a malicious image |
| No EnrollZ | No operator control over device identity — ongoing vendor CA dependency |
| No Secure Boot | No firmware-level image verification — a tampered image can execute |
| No AttestZ | No proof of boot integrity — a compromised device can lie about its state |


## Who Supports What?

The OpenConfig secure turn-up stack requires support from both the **device vendor** (hardware TPM, factory-provisioned keys, firmware) and the **network operating system** (gRPC services that expose EnrollZ, AttestZ, CertZ endpoints). Not all vendors have implemented the full stack.

| Capability | Nokia SR Linux | Cisco IOS XR | Arista EOS | Juniper Junos | SONiC |
|------------|:-:|:-:|:-:|:-:|:-:|
| **TPM 2.0 hardware** | ✅ | ✅ | ✅ | ✅ | ✅ ¹ |
| **IDevID / IAK certificates** | ✅ | ✅ ² | ✅ | ✅ | ❌ |
| **Secure Boot** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **BootZ** | — | ✅ | ✅ | ❌ ³ | ❌ |
| **EnrollZ** | ✅ | ✅ | ✅ | ❌ | ❌ |
| **AttestZ** | ✅ | ✅ | ✅ | ❌ ⁴ | ❌ |
| **CertZ** | ✅ | ✅ | ✅ | ❌ | ❌ |

**Notes:**

1. TPM availability depends on the hardware platform (e.g., Dell PowerSwitch platforms include TPM).
2. Cisco uses the term **SUDI** (Secure Unique Device Identifier) for its IDevID equivalent. TCG-compliant TPM with ECC P-384 was introduced in IOS XR Release 25.4.1 on 8800 RP2-S variants.
3. Juniper supports [RFC 8572 sZTP](https://www.juniper.net/documentation/us/en/software/junos/junos-install-upgrade/topics/concept/secure-ztp-understanding.html) (the IETF standard), but not the OpenConfig BootZ protocol.
4. Juniper has native TPM attestation via the `request system-integrity-attestation` CLI command (since Junos 22.4R1), but does not expose the OpenConfig gNSI AttestZ gRPC API.


## Nokia SR Linux

Nokia SR Linux has the most complete implementation of the OpenConfig secure turn-up stack among commercially available network operating systems.

**Supported platforms for EnrollZ/AttestZ:**
- 7250 IXR-6e and IXR-10e (CPM4 with Root of Trust)
- 7250 IXR-X1b / IXR-X3b
- 7250 IXR-X4
- 7250 IXR-18e (added in Release 25.7.1)

**What is implemented:**

| Protocol | RPCs | Details |
|----------|------|---------|
| **EnrollZ** | `GetIakCert`, `RotateOIakCert` | Retrieves vendor IAK/IDevID certs, installs operator oIAK/oIDevID certs. Supports certificate chains up to 6 certificates. |
| **AttestZ** | `Attest` | Returns TPM PCR quotes signed with IAK, verified against operator CA. Relies on Measured Boot. |
| **CertZ** | `Rotate`, `CanGenerateCSR`, `AddProfile`, `DeleteProfile`, `GetProfileList` | Full certificate lifecycle management with transactional rollback. |

Nokia provisions IDevID and IAK key pairs in the TPM during manufacturing, with certificates signed by the Nokia Factory CA. The control cards support dual-card enrollment — the active card proxies RPCs to the standby card.

> **Documentation:** [Nokia SR Linux gNSI documentation](https://documentation.nokia.com/srlinux/26-7/books/system-mgmt/gnsi.html)


## Cisco IOS XR

Cisco implements the OpenConfig secure turn-up protocols on the **8000 Series** and **8800 Series** routers running IOS XR.

**Supported platforms:**
- Cisco 8000 Series routers
- Cisco 8800 Series (RP2-S variants) — TCG-compliant TPM 2.0 introduced in Release 25.4.1

**What is implemented:**

| Protocol | Details |
|----------|---------|
| **BootZ** | Supported via `ztp bootz` CLI. Device receives bootstrap data from a BootZ server after DHCP redirect. |
| **EnrollZ** | `GetIakCert` and `RotateOIakCert` for TPM 2.0 enrollment. Uses SUDI (Cisco's IDevID equivalent) as the initial device identity. |
| **AttestZ** | TPM 2.0 attestation with PCR 0–8 measurements. SHA-384 PCR bank. |
| **CertZ** | gNSI Certz for certificate rotation. |

Cisco's implementation uses ECC P-384 key pairs and includes a fallback mechanism (AIKIDO-based keys) when TCG-compliant TPM hardware is not available. Secure Boot verifies the full chain from BIOS through bootloader, kernel, and IOS XR components, extending measurements into PCRs.

> **Documentation:** [Cisco IOS XR gRPC Authentication — gNSI EnrollZ and AttestZ](https://www.cisco.com/c/en/us/td/docs/iosxr/cisco8000/programmability/b-programmability-configuration-guide-cisco8000/m-grpc-authentication.html) · [Cisco IOS XR CertZ walkthrough](https://xrdocs.io/programmability/blogs/gnsi-certz-tls-certificate-lifecycle-on-cisco-ios-xr)


## Arista EOS

Arista is a key contributor to the OpenConfig secure provisioning specifications — Arista authored the [OVGS protobuf definition](https://github.com/openconfig/ovgs/blob/main/ovgs.proto).

**What is implemented:**

| Protocol | Details |
|----------|---------|
| **BootZ** | Supported for initial device provisioning. |
| **EnrollZ** | Supported — can be enabled via gNSI configuration. |
| **AttestZ** | Supported — can be enabled via gNSI configuration. |
| **CertZ** | Supported — gNSI Certz for certificate rotation. |
| **OVGS** | Arista operates the OVGS server for Arista devices. |

> **Note:** A [security advisory (CVE-2026-73447)](https://www.arista.com/en/support/advisories-notices/security-advisory/24718-security-advisory-0162) affects gNSI Certz and BootZ in certain EOS releases. Ensure you are running patched versions (4.36.1F, 4.35.6M, 4.34.7.1M, or 4.33.9M or later).


## Juniper Junos

Juniper supports TPM-based device identity and attestation, but through **Juniper-native interfaces** rather than the OpenConfig gNSI APIs.

**TPM DevID support (IDevID):**

Supported on a wide range of platforms, introduced at different times:

| Platform family | Introduced |
|----------------|------------|
| MX240 / MX480 / MX960 | Junos 22.2R1 |
| PTX10004 / PTX10008 / PTX10016 | Junos Evolved 22.4R1 |
| SRX1600 / SRX2300 | Junos 23.4R1 |
| ACX7332 / ACX7348 | Junos Evolved 24.2R1 |
| MX10004 / MX10008 | Junos 25.2R1 |
| MX301 | Junos 25.4R1 |

**Attestation:**
- Junos supports remote attestation via the `request system-integrity-attestation` CLI command (since Junos 22.4R1). This returns a TPM quote with PCR values and a nonce, but through a Juniper-specific interface — not the OpenConfig `Attest` gRPC RPC.

**Secure Boot:**
- UEFI 2.4-based Secure Boot, enabled by default on supported platforms.

**sZTP:**
- Juniper supports [RFC 8572 sZTP](https://www.juniper.net/documentation/us/en/software/junos/junos-install-upgrade/topics/concept/secure-ztp-understanding.html) for secure bootstrapping, but not the OpenConfig BootZ protocol.

> **Key difference:** Juniper has the hardware foundations (TPM 2.0, Secure Boot, IDevID) and native attestation capabilities, but has not adopted the OpenConfig gNSI service APIs (EnrollZ, AttestZ, CertZ). Operators using Juniper devices in a multi-vendor fleet would need to use Juniper-specific tooling for these functions.

> **Documentation:** [Juniper TPM DevID](https://apps.juniper.net/feature-explorer/feature/9280) · [Juniper Remote Attestation CLI](https://www.juniper.net/documentation/us/en/software/junos/cli-reference/topics/ref/command/request-system-integrity-attestation.html)


## SONiC

[SONiC](https://sonicfoundation.dev/) (Software for Open Networking in the Cloud) is an open-source network OS originally developed by Microsoft and now maintained by the SONiC Foundation. It supports some foundational security features but has not yet implemented the OpenConfig gNSI service APIs.

**What is supported:**

| Capability | Details |
|------------|---------|
| **Secure Boot** | UEFI Secure Boot supported on platforms from NVIDIA, Dell, and others. SONiC allows operators to sign images with their own keys — no vendor lock-in. |
| **Secure Upgrade** | Signed image verification during software upgrades. |
| **TPM hardware** | Available on supported platforms (e.g., Dell PowerSwitch includes TPM). |
| **gNMI** | Supported for telemetry and configuration. |

**What is not yet implemented:**
- BootZ, EnrollZ, AttestZ, CertZ — the OpenConfig gNSI service endpoints are not available.
- IDevID / IAK certificate provisioning during manufacturing — depends on the hardware vendor.

> **Future outlook:** The [OCP WAN Router Security](https://www.opencompute.org/documents/ocp-wan-router-security-2025-final-pdf/) specification was authored by Google, Microsoft, and Meta — all major SONiC contributors. SONiC is also the reference OS for [OCP](https://www.opencompute.org/) network devices. As the OCP specification matures, SONiC support for the full secure turn-up stack is a reasonable expectation.

> **Documentation:** [SONiC Secure Boot (NVIDIA)](https://developer.nvidia.com/blog/protect-your-network-with-secure-boot-in-sonic/) · [Dell SONiC UEFI Secure Boot](https://www.dell.com/support/kbdoc/en-us/000415396/dell-networking-sonic-os-uefi-secure-boot) · [SONiC Secure Upgrade design](https://github.com/sonic-net/SONiC/blob/master/doc/secure_upgrade/secure_upgrade.md)


---

[← Previous: CertZ](06_certz.md) · [Next: Hands-On Lab →](08_hands_on_lab.md)
