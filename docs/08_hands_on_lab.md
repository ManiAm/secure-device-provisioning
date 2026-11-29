# Hands-On Lab — Secure Turn-Up with Emulators

This lab walks through the full secure device provisioning lifecycle using the OpenConfig reference emulators. No physical network hardware or real TPM is required.

## Lab Architecture

The lab has two sides: the **device** (the network switch being provisioned) and the **operator** (the network owner's infrastructure). Each side is built from OpenConfig emulator components:

<img src="../pics/lab.png" alt="segment" width="900">

**Device side** — simulates the network switch being provisioned:

| Component | What it does |
|-----------|-------------|
| **swtpm** | Software TPM 2.0 — holds EK, DevID, and AK key pairs, responds to TPM commands |
| **BootZ client emulator** | Simulates the device at first boot — connects to the BootZ server, presents its IDevID certificate, receives bootstrap data |
| **Device emulator (port 4321)** | Hosts EnrollZ and AttestZ gRPC endpoints — the operator-side services connect here |

**Operator side** — simulates the network owner's infrastructure:

| Component | What it does |
|-----------|-------------|
| **BootZ server emulator** | Serves bootstrap data (OS image, config, security profiles) to the device over gRPC |
| **EnrollZ/AttestZ service emulator** | Connects to the device's gRPC endpoints — runs enrollment (verify vendor certs → issue owner certs) and attestation (verify PCR quotes) |
| **Owner CA** | Signs oIAK and oIDevID certificates during enrollment |

> **What about DHCP and OVGS?** In this lab, we skip DHCP and OVGS. The BootZ client emulator takes the server address directly from a config file (no DHCP discovery needed). The ownership vouchers and IDevID certificates are pre-generated in the config file (simulating what OVGS would provide in production). This lets us focus on the core protocols.

> **HSM setup:** In production, the Owner CA's private keys should be stored in a **hardware HSM** (e.g., YubiHSM, Thales Luna, AWS CloudHSM) — tamper-resistant hardware that prevents key extraction. For a hands-on introduction to HSM concepts using **SoftHSM2** (a software HSM emulator), see the [HSM hands-on guide](https://github.com/ManiAm/HSM/blob/master/docs/03_hsm_hands_on.md). For this lab, we use `openssl` to generate CA keys directly on disk — the simplest option for learning the protocol flow.


## Prerequisites

### Required Tools

| Tool | Version | Purpose |
|------|---------|---------|
| **Go** | 1.22+ | The emulators are written in Go |
| **Bazel** | 7.0+ | Build system used by the OpenConfig repositories |
| **gcc/g++** | — | C/C++ compiler required by Bazel's toolchain detection |
| **swtpm** | 0.8+ | Software TPM 2.0 emulator |
| **tpm2-tools** | 5.5+ | Command-line tools for interacting with the TPM |
| **openssl** | 3.0+ | Generating certificates and keys for the lab PKI |

> **Tested on:** Ubuntu 26.04 LTS (Resolute Raccoon)

### Install on Ubuntu/Debian

```bash
# Go (check https://go.dev/dl/ for latest version)
wget https://go.dev/dl/go1.22.4.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.4.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

# Bazel via Bazelisk (recommended)
go install github.com/bazelbuild/bazelisk@latest
export PATH=$PATH:$(go env GOPATH)/bin

# Create a symlink so 'bazel' resolves to bazelisk system-wide
sudo ln -sf $(go env GOPATH)/bin/bazelisk /usr/local/bin/bazel

# C/C++ toolchain (required by Bazel for building protobuf and other native code)
sudo apt-get update
sudo apt-get install -y gcc g++ build-essential

# swtpm and tpm2-tools
sudo apt-get install -y swtpm swtpm-tools tpm2-tools

# openssl (usually pre-installed)
sudo apt-get install -y openssl
```

### Verify Installation

```bash
go version          # go1.22.x or later
bazel --version     # bazel 7.x.x
swtpm --version     # TPM emulator version 0.8.x
tpm2_getrandom --version   # tpm2-tools version
openssl version     # OpenSSL 3.x.x
```


## Step 1: Clone the OpenConfig Repositories

```bash
mkdir -p ~/secure-turn-up-lab && cd ~/secure-turn-up-lab

# BootZ — contains both server and client emulators
git clone https://github.com/openconfig/bootz.git

# AttestZ — contains EnrollZ/AttestZ service emulator
git clone https://github.com/openconfig/attestz.git
```


## Step 2: Start the Software TPM (swtpm)

The software TPM emulates the hardware TPM chip on a real device. It listens on a TCP socket so the device-side emulators can send TPM commands to it.

```bash
# Create a directory for the TPM state
mkdir -p ~/secure-turn-up-lab/swtpm-state

# Start swtpm in server mode (TCP socket on port 2321)
swtpm socket \
  --tpmstate dir=~/secure-turn-up-lab/swtpm-state \
  --tpm2 \
  --ctrl type=tcp,port=2322 \
  --server type=tcp,port=2321 \
  --flags not-need-init,startup-clear \
  --log level=5
```

This starts the TPM emulator with:
- **Port 2321** — TPM command channel (where TPM commands are sent)
- **Port 2322** — control channel (for management operations like reset)
- **`startup-clear`** — simulates a fresh power-on (all PCRs start at zero)

> **What are PCRs starting at zero?** On a real device, the firmware extends PCRs during boot. In this lab, we will manually extend them in [Step 5](#step-5-simulate-boot-measurements-pcr-values) to simulate a measured boot sequence.

**Verify the TPM is running** (in a new terminal):

```bash
# Set the TPM device to use the TCP socket
export TPM2TOOLS_TCTI="swtpm:host=127.0.0.1,port=2321"

# Read a random value from the TPM — if this works, the TPM is running
tpm2_getrandom 8 --hex
```


## Step 3: Create the Lab PKI (Certificates and Keys)

A real deployment involves two separate certificate authorities — the **vendor CA** (run by the device manufacturer) and the **owner CA** (run by the network operator). In this lab, we create both using `openssl`.

```bash
mkdir -p ~/secure-turn-up-lab/pki && cd ~/secure-turn-up-lab/pki
```

### 3a: Vendor CA (simulates the device manufacturer)

The vendor CA signs the IDevID and IAK certificates — the factory-installed identities that ship with the device.

```bash
# Generate the vendor CA key pair and self-signed certificate
openssl ecparam -genkey -name secp384r1 -noout -out vendor_ca.key
openssl req -new -x509 -key vendor_ca.key \
  -out vendor_ca.pem -days 3650 \
  -subj "/CN=Lab Vendor Certificate Authority"
```

### 3b: Owner CA (simulates the network operator)

The owner CA signs the oIAK and oIDevID certificates during enrollment — replacing the vendor's certificates with the operator's own.

```bash
# Generate the owner CA key pair and self-signed certificate
openssl ecparam -genkey -name secp384r1 -noout -out owner_ca.key
openssl req -new -x509 -key owner_ca.key \
  -out owner_ca.pem -days 3650 \
  -subj "/CN=Lab Owner Certificate Authority"
```

### 3c: IDevID Key Pair and Certificate (device identity)

This simulates what the vendor provisions in the TPM during manufacturing. In a real device, the private key is generated inside the TPM and never leaves it. In this lab, we generate it externally.

```bash
# Generate the IDevID key pair
openssl ecparam -genkey -name secp384r1 -noout -out idevid.key

# Create a Certificate Signing Request (CSR) with the device serial number
openssl req -new -key idevid.key \
  -out idevid.csr \
  -subj "/CN=IDevID for Control Card 1234A/serialNumber=1234A"

# Sign with the vendor CA
openssl x509 -req -in idevid.csr \
  -CA vendor_ca.pem -CAkey vendor_ca.key -CAcreateserial \
  -out idevid.pem -days 3650
```

> **Why "1234A"?** This is the control card serial number. The BootZ config file uses it to identify the device. You can use any identifier — just keep it consistent across the config and certificates.

### 3d: Verify the PKI

```bash
# Verify the IDevID certificate was signed by the vendor CA
openssl verify -CAfile vendor_ca.pem idevid.pem
# Expected output: idevid.pem: OK

# View the IDevID certificate details
openssl x509 -in idevid.pem -text -noout | head -20
```

You now have:

| File | What it is |
|------|-----------|
| `vendor_ca.key` / `vendor_ca.pem` | Vendor CA key pair and certificate |
| `owner_ca.key` / `owner_ca.pem` | Owner CA key pair and certificate |
| `idevid.key` / `idevid.pem` | Device IDevID key pair and certificate (signed by vendor CA) |


## Step 4: Run the BootZ Emulators

The BootZ flow is the first active protocol. The device (client) connects to the operator's BootZ server and receives its bootstrap data.

### 4a: Configure the BootZ Server

The BootZ emulators share a configuration file (`bootz_config.textproto`) that defines the server address, device chassis details, ownership vouchers, and IDevID certificates. The repository includes a pre-populated example:

```bash
cd ~/secure-turn-up-lab/bootz
cat testdata/bootz_config.textproto
```

The key fields in this config:

| Field | Purpose |
|-------|---------|
| `server_address` / `server_port` | Where the BootZ server listens (default: `127.0.0.1:15006`) |
| `trust_anchor` | The BootZ server's TLS certificate and key |
| `owner_certificate` | The ownership certificate (Pinned Domain Certificate) used to sign bootstrap data |
| `vendor_ca_certs` | The vendor's CA certificate — used to verify the device's IDevID |
| `chassis` | Device details: serial numbers, ownership vouchers, IDevID certs for each control card |
| `intended_image` | The OS image the device should run |

> **For this lab**, the included `bootz_config.textproto` already has pre-generated certificates and ownership vouchers. You can use it as-is to see the protocol in action, then later replace the certificates with the ones you generated in [Step 3](#step-3-create-the-lab-pki-certificates-and-keys).

### 4b: Build and Run the BootZ Server

```bash
cd ~/secure-turn-up-lab/bootz

# Build the server emulator
bazel build //server/emulator:*

# Run the server
bazel run //server/emulator -- \
  --config_file=$(pwd)/testdata/bootz_config.textproto \
  --alsologtostderr
```

You should see:

```
=============================================================================
=========================== BootZ Server Emulator ===========================
=============================================================================
```

The server is now listening on `127.0.0.1:15006`, waiting for the device to connect.

### 4c: Build and Run the BootZ Client (Device Side)

In a **new terminal**:

```bash
cd ~/secure-turn-up-lab/bootz

# Build the client emulator
bazel build //client:*

# Run the client (simulates the device requesting bootstrap data)
# NOTE: Run the binary directly from the client/ directory so it can find
# the test image file at the relative path "../testdata/image.bin".
# Using "bazel run" changes the working directory and breaks this path.
cd client && ../bazel-bin/client/client_/client \
  --config_file=$(pwd)/../testdata/bootz_config.textproto \
  --alsologtostderr
```

**What happens:**

1. The client reads the config file and constructs a chassis descriptor (manufacturer, serial numbers, control cards).
2. The client opens a TLS connection to the BootZ server, presenting its IDevID certificate.
3. The server validates the IDevID against the vendor CA trust bundle.
4. The server returns signed bootstrap data (OS image, config, security profiles).
5. The client validates the ownership voucher and the signature over the bootstrap data.
6. The client logs success — the device is now "bootstrapped."

> **Streaming mode:** To test the newer bidirectional streaming flow (covered in the [BootZ doc](03_bootz.md#streaming-flow-bootstrapstreamv1)), add the `--streaming` flag to the client.


## Step 5: Simulate Boot Measurements (PCR Values)

After BootZ completes, a real device would boot its OS, with the firmware extending PCR values at each stage. In this lab, we manually extend PCRs in swtpm to simulate this:

```bash
export TPM2TOOLS_TCTI="swtpm:host=127.0.0.1,port=2321"

# Simulate firmware measurement (PCR 0)
echo -n "firmware-v1.0" | sha256sum | awk '{print $1}' | \
  xargs -I{} tpm2_pcrextend 0:sha256={}

# Simulate bootloader measurement (PCR 4)
echo -n "bootloader-v2.1" | sha256sum | awk '{print $1}' | \
  xargs -I{} tpm2_pcrextend 4:sha256={}

# Simulate OS kernel measurement (PCR 8)
echo -n "os-kernel-v3.0" | sha256sum | awk '{print $1}' | \
  xargs -I{} tpm2_pcrextend 8:sha256={}

# Simulate Secure Boot policy (PCR 7)
echo -n "secureboot-policy-v1" | sha256sum | awk '{print $1}' | \
  xargs -I{} tpm2_pcrextend 7:sha256={}
```

**Verify the PCR values:**

```bash
tpm2_pcrread sha256:0,4,7,8
```

You should see non-zero values for PCRs 0, 4, 7, and 8. Record these values — the AttestZ service will compare them against "expected" values during attestation.

> **Why this matters:** Each `tpm2_pcrextend` does exactly what real firmware does: `PCR_new = SHA256(PCR_old || measurement)`. The final values are a cryptographic summary of everything that "booted." If you change any measurement (e.g., modify `"firmware-v1.0"` to `"firmware-v1.1"`), the PCR values change and attestation would fail — this is how tamper detection works.


## Step 6: Run the EnrollZ Emulator

EnrollZ transitions the device from vendor-issued certificates to operator-issued certificates. The EnrollZ **service emulator** (operator side) connects to the **device emulator** (device side) over gRPC, retrieves the IAK and IDevID certificates, verifies them against the vendor CA, and installs operator-signed replacements.

### 6a: Build Both Emulators

The `attestz` repository contains two emulators:
- **Device emulator** (`device/emulator`) — simulates the switch's gRPC server that holds the vendor certificates
- **Service emulator** (`service/emulator`) — simulates the operator's enrollment service that connects to the device

```bash
cd ~/secure-turn-up-lab/attestz

# Build both the device emulator and the service emulator
bazel build //device/emulator:device_emulator //service/emulator:enrollz_emulator
```

### 6b: Start the Device Emulator (Device Side)

The device emulator runs a gRPC server on port 4321 that hosts the EnrollZ endpoints. It generates IAK and IDevID certificates signed by the vendor CA on startup.

```bash
cd ~/secure-turn-up-lab/attestz

# Start the device emulator with the vendor CA from Step 3
bazel run //device/emulator:device_emulator -- \
  --ca_cert=$HOME/secure-turn-up-lab/pki/vendor_ca.pem \
  --ca_key=$HOME/secure-turn-up-lab/pki/vendor_ca.key \
  --port=4321 \
  --alsologtostderr
```

You should see: `Device Emulator listening on [::]:4321 (mTLS: true)`

### 6c: Run the EnrollZ Service Emulator (Operator Side)

In a **new terminal**, run the EnrollZ service emulator which connects to the device:

```bash
cd ~/secure-turn-up-lab/attestz

# Run the EnrollZ service emulator
bazel run //service/emulator:enrollz_emulator -- \
  --vendor_ca_trust_bundle=$HOME/secure-turn-up-lab/pki/vendor_ca.pem \
  --owner_ca_cert=$HOME/secure-turn-up-lab/pki/owner_ca.pem \
  --owner_ca_key=$HOME/secure-turn-up-lab/pki/owner_ca.key \
  --client_ip=127.0.0.1 \
  --port=4321 \
  --alsologtostderr
```

| Flag | Purpose |
|------|---------|
| `--vendor_ca_trust_bundle` | The vendor's CA certificate — used to verify the device's IAK and IDevID certificates |
| `--owner_ca_cert` / `--owner_ca_key` | The operator's CA — used to sign the new oIAK and oIDevID certificates |
| `--client_ip` / `--port` | The device emulator's gRPC endpoint address (default port: `4321`) |

**What happens:**

1. The service emulator connects to the device emulator at `127.0.0.1:4321` over mTLS.
2. Calls `GetIakCert` — retrieves the device's IAK and IDevID certificates.
3. Verifies both certificates against the vendor CA trust bundle.
4. Issues **oIAK** and **oIDevID** certificates using the owner CA (same public keys, new certificates).
5. Calls `RotateOIakCert` — installs the operator-signed certificates on the device.
6. Logs: `Successfully enrolled control cards!`

> **Note:** The EnrollZ emulator includes pre-packaged owner CA files (`service/emulator/owner_ca_cert.pem` and `owner_ca_key.pem`). You can use those for a quick test, then switch to the PKI you generated in [Step 3](#step-3-create-the-lab-pki-certificates-and-keys) for a more realistic setup.

For a detailed explanation of the enrollment protocol, see the [EnrollZ doc](04_enrollz.md).


## Step 7: Attestation

After enrollment, the operator verifies the device's boot state through AttestZ. The AttestZ service sends a nonce to the device, the device produces a TPM quote (PCR values signed by the IAK), and the service verifies everything matches.

> **Note:** The AttestZ service emulator is under active development in the [openconfig/attestz](https://github.com/openconfig/attestz) repository (SUT controller added in v0.6.19). Check the repository for the latest instructions.

The attestation verification logic follows the steps described in the [AttestZ doc](05_attestz.md#attestation-steps):

1. The AttestZ service calls the device's `Attest` RPC with a random nonce.
2. The device asks swtpm to produce a quote: `TPM2_Quote` signs the selected PCR values and the nonce with the IAK private key.
3. The service verifies the oIAK certificate against the owner CA.
4. The service verifies the quote signature using the oIAK public key.
5. The service compares the PCR values against the expected values.

### Manual Attestation with tpm2-tools

While waiting for the full AttestZ emulator, you can verify attestation manually using `tpm2-tools`:

```bash
export TPM2TOOLS_TCTI="swtpm:host=127.0.0.1,port=2321"

# Flush any leftover transient objects from prior steps
# (swtpm has limited context slots and earlier operations may have filled them)
tpm2_flushcontext -t

# Generate a nonce (random value)
tpm2_getrandom 32 --hex > nonce.bin

# Create an attestation key (AK) in the TPM
tpm2_createek -c ek.ctx
tpm2_createak -C ek.ctx -c ak.ctx -u ak.pub -n ak.name

# Flush transient contexts again to free the EK context before quoting
tpm2_flushcontext -t

# Produce a PCR quote signed by the AK
tpm2_quote -c ak.ctx -l sha256:0,4,7,8 \
  -q $(cat nonce.bin) \
  -m quote.msg -s quote.sig -o pcr_values.bin

# Verify the quote signature
tpm2_checkquote -u ak.pub \
  -m quote.msg -s quote.sig -f pcr_values.bin \
  -q $(cat nonce.bin)
```

If verification succeeds, you see output confirming the quote is valid — this is the same check the AttestZ service performs programmatically.

**Test tamper detection:** Change a PCR value and try again:

```bash
# Extend PCR 0 with an unexpected value (simulates tampered firmware)
echo -n "malicious-firmware" | sha256sum | awk '{print $1}' | \
  xargs -I{} tpm2_pcrextend 0:sha256={}

# Produce a new quote — the PCR values will be different
tpm2_quote -c ak.ctx -l sha256:0,4,7,8 \
  -q $(cat nonce.bin) \
  -m quote2.msg -s quote2.sig -o pcr_values2.bin
```

Compare `pcr_values.bin` and `pcr_values2.bin` — the values for PCR 0 will differ, which is exactly how AttestZ detects that something changed in the boot chain.


## Putting It All Together

The complete lab flow, mapped to the [secure turn-up lifecycle](01_overview.md#the-secure-turn-up-lifecycle):

| Phase | Protocol | Lab Step | What you did |
|-------|----------|----------|-------------|
| Phase 1 | OVGS | (simulated) | Pre-generated ownership vouchers and IDevID certs in `bootz_config.textproto` |
| Phase 2 | BootZ | Steps 4a–4c | Device received bootstrap data from the BootZ server |
| Phase 2 | EnrollZ | Steps 6a–6c | Started device emulator, then enrolled — vendor certs replaced with operator-issued oIAK/oIDevID |
| Phase 2 | AttestZ | Step 7 | TPM quote verified — device booted expected software |
| Phase 3 | CertZ | (future) | Production mTLS certificate rotation (can be tested with [ContainerLab + SR Linux](07_vendor_support.md#nokia-sr-linux)) |


## References

- [OpenConfig BootZ emulators](https://github.com/openconfig/bootz) — server and client emulator source code
- [OpenConfig EnrollZ/AttestZ service emulator](https://github.com/openconfig/attestz/tree/main/service/emulator) — owner-side service emulator
- [OpenConfig device emulator](https://github.com/openconfig/attestz/tree/main/device/emulator) — device-side gRPC server emulator
- [swtpm](https://github.com/stefanberger/swtpm) — software TPM 2.0 emulator
- [tpm2-tools](https://github.com/tpm2-software/tpm2-tools) — command-line TPM tools
- [HSM hands-on guide](https://github.com/ManiAm/HSM/blob/master/docs/03_hsm_hands_on.md) — setting up SoftHSM2 for a production-grade Owner CA

---

[← Previous: Vendor Support](07_vendor_support.md)
