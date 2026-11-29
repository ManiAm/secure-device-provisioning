# Secure Device Provisioning

How network operators securely turn up network devices at scale — from factory-fresh hardware to a fully attested, production-ready state — using the OpenConfig BootZ, EnrollZ, and AttestZ protocols.

## Concepts

| # | Document | Description |
|---|----------|-------------|
| 1 | [Overview](docs/01_overview.md) | The problem, traditional ZTP vs. secure turn-up, the OpenConfig protocol stack, and how BootZ, EnrollZ, and AttestZ fit together as a lifecycle |

## Protocols

| # | Document | Description |
|---|----------|-------------|
| 2 | [OVGS](docs/02_ovgs.md) | Ownership Voucher gRPC Service — retrieving ownership vouchers and EK data from the equipment vendor before device install |
| 3 | [BootZ](docs/03_bootz.md) | Secure bootstrapping — delivering signed OS images, configuration, and security profiles over an authenticated gRPC channel |
| 4 | [EnrollZ](docs/04_enrollz.md) | TPM identity enrollment — transitioning from vendor-issued certificates to owner-issued certificates using the device's TPM |
| 5 | [AttestZ](docs/05_attestz.md) | Remote attestation — verifying that a device booted the expected software by checking TPM PCR quotes |
| 6 | [CertZ](docs/06_certz.md) | Certificate management — rotating production mTLS certificates, trust bundles, and CRLs on attested devices |
| 7 | [Vendor Support](docs/07_vendor_support.md) | Which network operating systems support the secure turn-up stack — Nokia SR Linux, Cisco IOS XR, Arista EOS, Juniper Junos, and SONiC |

## Hands-On

| # | Document | Description |
|---|----------|-------------|
| 8 | [Hands-On Lab](docs/08_hands_on_lab.md) | End-to-end lab using OpenConfig emulators and a software TPM — BootZ, EnrollZ, and AttestZ without physical hardware |

## Related Projects

This project ties together concepts from several foundational topics:

- [Secure Boot](https://github.com/ManiAm/secure-boot) — Firmware-level enforcement that only signed software executes at boot
- [TPM](https://github.com/ManiAm/TPM) — Hardware root of trust: endorsement keys, attestation keys, PCRs, and quotes
- [HSM](https://github.com/ManiAm/HSM) — Protects the operator's CA and signing keys used to issue certificates
- [ZTP](https://github.com/ManiAm/GNS-Sonic-ZTP) — Traditional (non-secure) Zero Touch Provisioning with SONiC on GNS3
