# Overview — Secure Device Provisioning


## The Problem: Deploying Network Devices at Scale

A large network operator may deploy hundreds or thousands of routers and switches across data centers, regional hubs, and remote sites. Each device arrives from the factory and needs to be configured before it can carry production traffic. At this scale, manually logging into each device is not practical — operators need automated provisioning.


## Traditional ZTP

Zero Touch Provisioning (ZTP) solves this operational challenge. A device boots with no configuration, obtains network settings via DHCP, downloads a provisioning payload (configuration files, scripts, OS images) from a server, and applies it — all without manual intervention. For a detailed walkthrough of traditional ZTP using SONiC on GNS3, see the [GNS-Sonic-ZTP project](https://github.com/ManiAm/GNS-Sonic-ZTP).

A simplified traditional ZTP flow:

```
Device powers on
  │
  ├── DHCP discover → DHCP server responds with IP + provisioning URL
  │
  ├── Download ztp.json from provisioning server (TFTP/HTTP)
  │
  ├── Download config_db.json, scripts, OS image
  │
  └── Apply configuration → device is operational
```

This works well for getting devices configured quickly — but it was designed for convenience, not security.


## Why Traditional ZTP Is Not Enough

Network devices sit at critical points in the infrastructure. A compromised router can intercept, redirect, or manipulate all traffic passing through it. Before trusting a device with production traffic, the operator needs to answer three fundamental questions:

1. **Is this a genuine device?** Not a counterfeit or tampered unit placed into the network.
2. **Is it running authorized software?** Not a modified OS image that could exfiltrate traffic.
3. **Can the boot state be verified?** Not simply trusting the device's own claim that it booted correctly.

Traditional ZTP answers none of these. It has the following security gaps:

| Gap | What can go wrong |
|-----|-------------------|
| **No device authentication** | The DHCP server cannot verify that the requesting device is genuine. A rogue device on the same network segment receives the same provisioning data. |
| **No server authentication** | The device does not verify the identity of the DHCP or provisioning server. A rogue server can deliver malicious configurations or software. |
| **No image integrity** | Downloaded OS images and configurations are not cryptographically verified. A man-in-the-middle attacker can substitute a modified image. |
| **No boot verification** | After provisioning, there is no mechanism to verify that the device actually booted the expected software. |
| **No audit trail** | There is no cryptographic proof of what happened during provisioning. |

> **Note on identification vs. authentication:** ZTP does support device *identification*. For example, [SONiC sets DHCP Option 61](https://github.com/ManiAm/GNS-Sonic-ZTP#device-identification-in-ztp) to `SONiC##product-name##serial-no`, allowing the DHCP server to serve different configurations per device. However, identification is not authentication — these identifiers are self-reported with no cryptographic proof. Any device on the network can spoof a MAC address or serial number to impersonate another device and receive its provisioning data.

In a trusted lab or a tightly controlled data center, these gaps may be acceptable. In geographically distributed networks where devices are deployed to remote sites with limited physical security, they are not.


## Secure Zero Touch Provisioning (sZTP)

The [IETF](https://www.ietf.org/) (Internet Engineering Task Force) addressed some of these gaps in [RFC 8572](https://datatracker.ietf.org/doc/html/rfc8572). sZTP introduces ownership vouchers ([RFC 8366](https://datatracker.ietf.org/doc/html/rfc8366)) and signed artifacts into the provisioning process, enabling two-way trust: the device can verify it is talking to the correct owner, and the owner can verify the device is genuine.

However, sZTP leaves the specific boot data format undefined — each vendor defines its own bootstrapping payload. There is no standardized way to specify "install this OS version, apply this configuration, enroll the device identity, and attest the boot state." This is where the OpenConfig protocol stack comes in.


## The OpenConfig Secure Turn-Up Stack

[OpenConfig](https://www.openconfig.net/) is an operator-led consortium (Google, Microsoft, Meta, and others) that develops vendor-neutral network management interfaces. Building on the sZTP foundation, OpenConfig defines a set of [gRPC](https://grpc.io/)-based protocols that together provide a complete, vendor-agnostic secure turn-up workflow. These protocols are codified in the OCP (Open Compute Project) [WAN Router Security](https://www.opencompute.org/documents/ocp-wan-router-security-2025-final-pdf/) base specification (v0.3.0, September 2025).

| Year | Milestone |
|------|-----------|
| **2019** | IETF publishes [RFC 8572](https://datatracker.ietf.org/doc/html/rfc8572) (sZTP) — the foundation that BootZ evolves from |
| **2021** | OpenConfig creates the [gNSI](https://github.com/openconfig/gnsi) (gRPC Network Security Interface) repository — home of CertZ and other security services |
| **2023** | [BootZ](https://github.com/openconfig/bootz) and [EnrollZ/AttestZ](https://github.com/openconfig/attestz) repositories created — the individual secure turn-up protocols take shape |
| **2025** | OCP [WAN Router Security](https://www.opencompute.org/documents/ocp-wan-router-security-2025-final-pdf/) base specification formalized (v0.3.0, September 2025) — codifying the complete stack |

> **What is gRPC?** gRPC is a high-performance remote procedure call framework. It lets a client call functions on a remote server as if they were local. Every protocol in this stack uses gRPC over [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) (Transport Layer Security) to encrypt and authenticate all communication between parties.

### Protocols

The stack consists of five protocols. Each is covered in detail in its own document:

| Protocol | Repository | Purpose |
|----------|-----------|---------|
| **[OVGS](https://github.com/openconfig/ovgs)** | `openconfig/ovgs` | Retrieves ownership vouchers and TPM Endorsement Key (EK) data from the equipment vendor before the device is installed |
| **[BootZ](https://github.com/openconfig/bootz)** | `openconfig/bootz` | Delivers signed bootstrap data (OS image, configuration, credentials, security profiles) to the device over gRPC |
| **[EnrollZ](https://github.com/openconfig/attestz)** | `openconfig/attestz` | Verifies the device's vendor-issued TPM certificates and replaces them with operator-issued certificates |
| **[AttestZ](https://github.com/openconfig/attestz)** | `openconfig/attestz` | Verifies the device's boot state by checking TPM PCR quotes against expected values |
| **[CertZ](https://github.com/openconfig/gnsi/tree/main/certz)** | `openconfig/gnsi` | Rotates production mTLS certificates on the device after attestation succeeds |

> **Note:** EnrollZ and AttestZ are defined in the same repository (`openconfig/attestz`) because they share common data structures and are tightly coupled in the workflow.

<img src="../pics/openconfig-secure-turn-up.png" alt="OpenConfig Secure Turn-Up Architecture" width="750">

### The Role of the TPM

The **TPM** (Trusted Platform Module), shown in the bottom-right of the diagram, is a dedicated security chip on the device motherboard. It is the hardware root of trust that makes the entire stack work. The TPM holds identity keys and signs attestation quotes — and its private keys can never be extracted, even by the device's own operating system. Every protocol in the stack depends on it.

The TPM carries three cryptographic keys, created by two different manufacturers:

| Who | What they make | What they provision in the TPM |
|-----|----------------|-------------------------------|
| **TPM manufacturer** (e.g., Infineon, STMicroelectronics, Nuvoton) | The TPM chip itself | The **Endorsement Key (EK)** — proves the chip is genuine |
| **Device vendor** (e.g., Cisco, Arista, Nokia) | The router or switch that contains the TPM | The **Device Identity (DevID)** and **Attestation Key (AK)** — prove the device is genuine |

The TPM manufacturer and the device vendor are different companies. The TPM manufacturer produces the security chip. The device vendor purchases that chip, solders it onto the device's motherboard, and provisions additional identity keys during device manufacturing.

#### 1. Endorsement Key (EK)

The EK is the TPM's **birth certificate**. It is created when the TPM chip is manufactured — before the chip is even installed in a network device. The TPM manufacturer signs an **EK certificate** that says: *"This is a genuine TPM chip that we manufactured."*

| | |
|---|---|
| **Created by** | TPM chip manufacturer |
| **Certificate signed by** | TPM manufacturer's CA |
| **What it proves** | The TPM hardware is genuine — not a counterfeit or emulated chip |
| **Key type** | Restricted decryption key (for non-user devices like network equipment, it may also support signing) |
| **Lifetime** | Permanent — the EK never changes and cannot be extracted from the TPM |

The EK is the foundation of the trust chain. If you cannot prove the TPM is genuine, none of the keys built on top of it can be trusted. The operator retrieves the EK from the vendor via [OVGS](02_ovgs.md) before the device is even powered on.

#### 2. Device Identity (DevID)

The DevID is the device's **network identity key** — the key pair the device uses to prove its identity over the network. Its associated certificate is what the device presents when establishing secure TLS connections. The DevID is defined by the [IEEE 802.1AR](https://1.ieee802.org/security/802-1ar/) standard (*Secure Device Identity*), which specifies how network devices should carry cryptographically verifiable identities.

| | |
|---|---|
| **Created by** | Device vendor during device manufacturing |
| **Certificate signed by** | Device vendor's CA |
| **What it proves** | This device has serial number Y |
| **Key type** | Signing key — can sign external data (such as TLS handshakes), enabling network authentication |
| **Lifetime** | Permanent key pair — the certificate can be replaced by the operator during [EnrollZ](04_enrollz.md) |
| **Standard** | [IEEE 802.1AR](https://1.ieee802.org/security/802-1ar/) — Secure Device Identity |

The DevID certificate includes the device's serial number in its subject field, binding the cryptographic identity to a specific physical device. This is what the [BootZ](03_bootz.md) server uses to verify that the connecting device is the genuine device the operator purchased.

#### 3. Attestation Key (AK)

The AK is a **restricted signing key** — it can only sign data that was generated inside the TPM itself. This restriction is enforced by the TPM hardware, meaning the AK cannot be tricked into signing arbitrary external data.

| | |
|---|---|
| **Created by** | Device vendor during device manufacturing |
| **Certificate signed by** | Device vendor's CA |
| **What it proves** | This device was manufactured by vendor X |
| **Key type** | TPM restricted signing key — can only sign TPM-generated structures |
| **Lifetime** | Permanent key pair — the certificate can be replaced by the operator during [EnrollZ](04_enrollz.md) |

The AK is what makes [remote attestation](https://github.com/ManiAm/TPM/blob/master/docs/02-TPM-internals.md#remote-attestation) possible. When an operator wants to verify what software a device booted, the device asks its TPM to produce a **quote** — a signed snapshot of the boot measurements stored in the TPM's Platform Configuration Registers (PCRs). The AK signs this quote, and the operator verifies the signature using the AK certificate. This is how [AttestZ](05_attestz.md) works.

> **Why "Initial"?** The formal standard names are **IAK** (Initial Attestation Key) and **IDevID** (Initial Device Identity). The "Initial" prefix distinguishes the factory-installed certificates from those the operator issues later. During [EnrollZ](04_enrollz.md), the operator replaces the vendor-signed certificates with its own — called **oIAK** and **oIDevID** (owner IAK and owner IDevID). The private keys in the TPM are never touched — `oIAK` and `oIDevID` are new **certificates only**, issued by the operator's CA for the same key pairs. Throughout these documents, IAK/IDevID refer to the keys and their vendor-signed certificates, while oIAK/oIDevID refer to the operator-signed certificates that replace them.

> For a deep dive into TPM internals, key hierarchies, and PCR-based attestation, see the [TPM project](https://github.com/ManiAm/TPM).


### The Secure Turn-Up Lifecycle

The complete lifecycle takes a device from the factory floor to carrying production traffic. It is organized into three phases, each handled by different protocols:

| Phase | Protocols | What happens |
|-------|-----------|-------------|
| **Phase 1 — Before device install** | OVGS | The operator retrieves ownership vouchers and EK data from the vendor. The device is not powered on yet. |
| **Phase 2 — During device install** | BootZ, EnrollZ, AttestZ, CertZ | The device boots, receives its bootstrap data (BootZ), transitions from vendor-issued to operator-issued TPM certificates (EnrollZ), undergoes initial boot-state verification (AttestZ), and receives its first production mTLS certificates (CertZ). |
| **Phase 3 — Ongoing operations** | AttestZ, CertZ | The operator periodically re-attests the device's boot state (AttestZ) and rotates production mTLS certificates before they expire (CertZ). |

The following diagram shows the end-to-end secure turn-up lifecycle:

<img src="../pics/openconfig-secure-lifecycle.png" alt="OpenConfig Secure Turn-Up Lifecycle" width="700">

---

[Next: OVGS →](02_ovgs.md)
