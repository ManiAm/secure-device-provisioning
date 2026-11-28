# BootZ — Secure Bootstrapping

## What Is BootZ?

[BootZ](https://github.com/openconfig/bootz) is an OpenConfig [gRPC](https://grpc.io/) service that securely delivers everything a network device needs to reach a fully manageable state — an OS image, boot configuration, credentials, and security profiles. It replaces the vendor-specific bootstrapping payloads of traditional sZTP with a standardized, vendor-neutral protocol.


## How BootZ Fits in the Lifecycle

BootZ is the **first active protocol** in the secure turn-up sequence. The operator has already obtained ownership vouchers via OVGS; now the device is powered on for the first time:

```
  ┌──────────────┐
  │     OVGS     │  Ownership voucher retrieval (already done)
  └──────┬───────┘
         ▼
  ┌──────────────┐
  │    BootZ     │  ◄── You are here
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


## Discovery: How the Device Finds the BootZ Server

When a device boots for the first time, it has no configuration — it does not know where the BootZ server is. The device uses [DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) (Dynamic Host Configuration Protocol), the same mechanism used in traditional ZTP, to discover the server automatically:

<img src="../pics/discovery.png" alt="BootZ discovery and bootstrap exchange" width="800">

1. **DHCP Discover** — The device broadcasts a Discover message on its management interface(s), including the MAC address of the active control card.

2. **DHCP Offer** — The operator's DHCP server responds with an IP address, gateway, and a `bootz://` URL in a redirect option (`OPTION_V4_SZTP_REDIRECT` / `OPTION_V6_SZTP_REDIRECT`).

3. **DHCP Request** — The device requests the offered address.

4. **DHCP Ack** — The DHCP server confirms the lease. The device now has an IP address and the BootZ server URL.

5. **gRPC/TLS Connect** — The device opens a TLS-encrypted gRPC connection to the BootZ server and presents its IDevID certificate (the factory-installed device identity certificate) to prove its identity.

6. **Signed Bootstrap Data** — The server returns bootstrap data signed with the ownership certificate. The device validates the signature using the ownership voucher, confirming the server is the legitimate owner. TLS encrypts all data in transit. The full exchange is detailed in the [Protocol Flow](#the-bootz-protocol-flow) section below.

> **DHCP-less mode:** Starting with BootZ v0.7, devices can also discover the BootZ server without DHCP — for environments where DHCP is unavailable or undesirable.


## The BootZ Server

The BootZ server is a gRPC service operated by the **network operator** (not the vendor). It is the only server the device needs to contact during initial bootstrapping. The server holds:

- **Bootstrap data** for each device (identified by chassis serial number and control card serial numbers).
- **Ownership vouchers** obtained in advance from the vendor's OVGS server.
- **OS images** to install on the device.
- **Initial configurations** including management credentials and security profiles.

The BootZ server is part of the operator's infrastructure and should be deployed in a secure, well-managed environment. The signing keys used to prepare bootstrap data should be [HSM-protected](https://github.com/ManiAm/HSM).


## What the Bootstrap Data Contains

The bootstrap data (`BootstrapDataResponse`) contains everything the device needs to reach a manageable state:

| Component | Description |
|-----------|------------|
| **Intended OS image** | The software image the device should run. If the device is already running this version, it skips the install. |
| **Boot password hash** | The hash to set as the bootloader password, preventing unauthorized local boot modifications. |
| **Server trust certificate** | The certificate the device should use to validate the BootZ server when reporting status back. |
| **Boot configuration** | The initial device configuration — management interfaces, routing, DNS, NTP, and other operational parameters. |
| **Security profiles** | Initial TLS profiles, trust bundles, and security policies that enable the device to serve gRPC endpoints for subsequent protocols (EnrollZ, AttestZ, CertZ). |
| **Credentials** | Initial credentials for authenticating subsequent connections, used until production mTLS certificates are issued after attestation. |

The bootstrap data is delivered over the TLS-encrypted gRPC session and signed using the ownership certificate associated with the device.


## The BootZ Protocol Flow

### Original Flow: `GetBootstrapData` / `ReportStatus`

The original BootZ protocol uses two RPCs (Remote Procedure Calls).

In this flow, the device presents its **IDevID certificate as the TLS client certificate** during the gRPC handshake. The server sends a TLS `CertificateRequest`, and the device responds with the IDevID certificate of the active control card. The server validates the certificate against the vendor's CA trust bundle and matches the serial number against the device inventory obtained from [OVGS](02_ovgs.md).

**Step 1 — Device requests bootstrap data:**

The device calls `GetBootstrapData` with a request containing:

| Field | Purpose |
|-------|---------|
| `chassis_descriptor` | Manufacturer, part number, serial number, and a list of control cards with their serial numbers and slot IDs |
| `control_card_state` | Current state of the active control card (NOT_INITIALIZED or INITIALIZED) |
| `nonce` | A random value the server must include in its signed response — proves the response is fresh, not replayed |

**Step 2 — Server responds with bootstrap data:**

The server identifies the device from the chassis descriptor, looks up its bootstrap data, and returns a response containing:
- The bootstrap data (OS image, configuration, credentials, security profiles).
- The **ownership voucher** and **ownership certificate** (also called the [Pinned Domain Certificate](02_ovgs.md#the-ovgs-workflow) in the OVGS workflow).
- A **signature** over the bootstrap data, generated using the ownership certificate and the device's nonce.

**Step 3 — Device verifies and applies bootstrap data:**

The device:
1. Validates the ownership voucher using the manufacturer's trust anchor embedded in its firmware — this authenticates the ownership certificate.
2. Verifies the signature over the bootstrap data using the ownership certificate and nonce — this proves the server is the legitimate owner and the response is fresh (not replayed).
3. Installs the OS image (if different from what is currently running).
4. Sets the bootloader password.
5. Applies the initial configuration and security profiles.
6. Reboots if a new OS image was installed.

**Step 4 — Device reports status:**

After applying the bootstrap data, the device calls `ReportStatus` to inform the BootZ server of the outcome. The server records the result and either proceeds with the next step (EnrollZ) or — if the report indicates failure — retries the bootstrap or marks the device out-of-service for investigation.

### Streaming Flow: `BootstrapStreamV1`

Newer versions of BootZ define a **bidirectional streaming RPC** (`BootstrapStreamV1`) that combines discovery, identity verification, bootstrap delivery, and status reporting into a single gRPC stream.

Unlike the original flow, the device does **not** present a TLS client certificate during the handshake. Instead, the device includes its IDevID certificate in the first stream message and proves possession of the corresponding private key through an **in-stream challenge-response**:

<img src="../pics/stream.png" alt="segment" width="800">

This approach lets the server verify the device's identity through the challenge-response exchange before delivering sensitive artifacts. It also allows the BootZ server to support both legacy and streaming clients in parallel — legacy clients present an IDevID certificate in the TLS handshake, while streaming clients do not.


## Ownership Verification

A critical part of BootZ is proving that the operator is the legitimate owner of the device. This prevents a rogue operator from bootstrapping a stolen device or a rogue device from obtaining an operator's configuration.

Authentication works at two layers:

| Direction | What is verified | Mechanism | Layer |
|-----------|-----------------|-----------|-------|
| **Device → Server** | Device is genuine (IDevID cert is valid) | IDevID as TLS client cert (original flow) or in-stream challenge-response (streaming flow) | TLS or gRPC stream |
| **Server → Device** | Server is the legitimate owner | Server signs response with ownership certificate; device validates it via the ownership voucher | Application (gRPC payload) |

The BootZ server obtains the ownership voucher and IDevID public keys from the vendor's OVGS service before the device is installed (see [OVGS](02_ovgs.md)). The device arrives from the factory with the **manufacturer's trust anchor** (root CA certificate) embedded in its firmware. During bootstrapping, the BootZ server sends the ownership voucher to the device. The device validates the voucher using this embedded trust anchor, confirming that the ownership certificate — and therefore the BootZ server — is legitimate.

This two-layer verification is what distinguishes BootZ from traditional ZTP.


## Connection to Secure Boot

BootZ delivers the OS image to the device, but it does not by itself verify that the device will only execute that image. That enforcement comes from [Secure Boot](https://github.com/ManiAm/secure-boot) — the firmware-level mechanism that verifies the digital signature of each boot component before executing it.

The relationship between BootZ and Secure Boot:

| | BootZ | Secure Boot |
|---|---|---|
| **When** | At provisioning time — delivers the OS image | At every boot — verifies the OS image before execution |
| **Where** | Between the BootZ server and the device (network protocol) | Inside the device firmware (local verification) |
| **What it checks** | "Is this the right device to receive this image?" | "Is this image signed by an authorized key?" |
| **What it prevents** | Delivering images to unauthorized devices | Executing unsigned or tampered images |

Together: BootZ ensures the right image reaches the right device, and Secure Boot ensures only signed images execute. [AttestZ](05_attestz.md) then verifies after the fact that both worked correctly.

The signing keys for boot images should be [HSM-protected](https://github.com/ManiAm/HSM) — if a signing key is compromised, an attacker can produce images that Secure Boot will accept as genuine.


## After BootZ

When BootZ completes successfully, the device is in a **bootstrapped but not yet trusted** state. Here is what that means:

- **Running the correct OS** — The intended software image is installed and active.

- **Configured for management** — Management interfaces, DNS, NTP, and security profiles are applied. The device is reachable over the network.

- **Listening for the next protocols** — The device is serving gRPC services on port 9339, ready for the EnrollZ and AttestZ workflows that come next.

- **Still using vendor-issued certificates** — The device identifies itself with the factory-installed IDevID certificate and carries the factory-installed IAK certificate for attestation. Both will be replaced with operator-issued certificates (oIDevID and oIAK) during [EnrollZ](04_enrollz.md).

At this point, the operator has **not yet verified** that the device's TPM is genuine ([EnrollZ](04_enrollz.md)) or that the device actually booted the expected software ([AttestZ](05_attestz.md)). Those verification steps come next.

---

[← Previous: OVGS](02_ovgs.md) · [Next: EnrollZ →](04_enrollz.md)
