# SecuBox

**CyberMind · Gondwana · Notre-Dame-du-Cruet · Savoie** | [FR](Home-FR) | [中文](Home-ZH)

Complete security appliance solution ported from OpenWrt to Debian bookworm. Designed for GlobalScale ARM64 boards (MOCHAbin, ESPRESSObin) and x86_64 systems.

---

## Build & Release Status

| Component | Status | Description |
|-----------|--------|-------------|
| ![Packages](https://img.shields.io/badge/Packages-Build-blue?logo=debian) | [![Build](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-packages.yml/badge.svg)](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-packages.yml) | Debian packages (131 debs) |
| ![Live USB](https://img.shields.io/badge/Live_USB-Build-blue?logo=linux) | [![Live USB](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-all-live-usb.yml/badge.svg)](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-all-live-usb.yml) | Bootable images (x64, ARM64) |
| ![Installer](https://img.shields.io/badge/Installer-ISO-blue?logo=data:image/svg+xml;base64,PHN2ZyBmaWxsPSIjZmZmIiB2aWV3Qm94PSIwIDAgMjQgMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PHBhdGggZD0iTTEyIDJjLTUuNTIgMC0xMCA0LjQ4LTEwIDEwczQuNDggMTAgMTAgMTAgMTAtNC40OCAxMC0xMC00LjQ4LTEwLTEwLTEweiIvPjwvc3ZnPg==) | [![Installer](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-installer-iso.yml/badge.svg)](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-installer-iso.yml) | GUI installer ISO |
| ![Eye Remote](https://img.shields.io/badge/Eye_Remote-Pi_Zero-purple?logo=raspberrypi) | [![Eye](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-eye-remote.yml/badge.svg)](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-eye-remote.yml) | USB gadget boot device |
| ![Multiboot](https://img.shields.io/badge/Multiboot-ARM64+x64-orange?logo=usb) | [![Multiboot](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-multiboot.yml/badge.svg)](https://github.com/CyberMind-FR/secubox-deb/actions/workflows/build-multiboot.yml) | Dual-arch live image |

## Development Metrics

| Metric | Value | Status |
|--------|-------|--------|
| ![Packages](https://img.shields.io/badge/Total_Packages-131-green) | **131** Debian packages | Production |
| ![Migration](https://img.shields.io/badge/Migration-94%25-brightgreen) | 123/131 completed | Active |
| ![API](https://img.shields.io/badge/API_Endpoints-2000+-blue) | REST + WebSocket | Stable |
| ![Architectures](https://img.shields.io/badge/Architectures-amd64_|_arm64-informational) | x86_64 + ARM64 | Supported |
| ![Version](https://img.shields.io/github/v/release/CyberMind-FR/secubox-deb?label=Latest) | v2.3.0 | Stable |

### Module Status

| Category | Count | Migrated | Status |
|----------|-------|----------|--------|
| 🟢 Core | 15 | 15 | ![100%](https://img.shields.io/badge/100%25-success) |
| 🟡 Security | 25 | 24 | ![96%](https://img.shields.io/badge/96%25-yellow) |
| 🔵 Network | 20 | 20 | ![100%](https://img.shields.io/badge/100%25-success) |
| 🟣 Apps | 35 | 33 | ![94%](https://img.shields.io/badge/94%25-yellow) |
| 🟠 Monitoring | 18 | 18 | ![100%](https://img.shields.io/badge/100%25-success) |
| 🔴 SOC | 18 | 13 | ![72%](https://img.shields.io/badge/72%25-orange) |

---

> **NEW v2.3.0 — Mitmproxy WAF + VirtualBox Support**
>
> Complete mitmproxy WAF module migration with LXC isolation, 90+ threat detection patterns, and HAProxy integration. VirtualBox VM images now available for instant testing.
>
> **What's New:**
> - Mitmproxy WAF with CrowdSec auto-banning
> - VirtualBox VDI images for easy VM setup
> - Eye Remote multi-arch OS flasher
> - Improved network detection for VMs and baremetal
>
> See [[Live-USB-VirtualBox]] for VM setup | [Download v2.3.0](https://github.com/CyberMind-FR/secubox-deb/releases/tag/v2.3.0)

---

## 🔴 BOOT — Quick Start

### VirtualBox (2 Minutes) ⭐

Test SecuBox instantly in VirtualBox — no USB drive needed:

```bash
# Download latest image
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-live-amd64-bookworm.img.gz
gunzip secubox-live-amd64-bookworm.img.gz

# Convert to VDI format
VBoxManage convertfromraw secubox-live-amd64-bookworm.img secubox-live.vdi --format VDI

# Create and start VM
curl -sLO https://raw.githubusercontent.com/CyberMind-FR/secubox-deb/master/image/create-vbox-vm.sh
chmod +x create-vbox-vm.sh
./create-vbox-vm.sh secubox-live.vdi
```

**One-liner with auto-download:**

```bash
curl -sL https://raw.githubusercontent.com/CyberMind-FR/secubox-deb/master/image/create-vbox-vm.sh | bash -s -- --download
```

See [[Live-USB-VirtualBox]] for full documentation.

### Live USB (Hardware) ⚡

Boot directly from USB on physical hardware:

```bash
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-live-amd64-bookworm.img.gz
zcat secubox-live-amd64-bookworm.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
```

See [[Live-USB]] for complete guide.

### APT Installation (Existing Debian)

```bash
curl -fsSL https://apt.secubox.in/install.sh | sudo bash
sudo apt install secubox-full   # or secubox-lite
```

See [[Installation]] for detailed instructions.

---

## 🟠 AUTH — Access Credentials

| Service | Username | Password |
|---------|----------|----------|
| **Web UI** | admin | secubox |
| **SSH** | root | secubox |
| **Access** | https://localhost:9443 | SSH port 2222 |

---

## 🟢 ROOT — System Requirements

| Board | SoC | Profile | Use Case |
|-------|-----|---------|----------|
| MOCHAbin | Armada 7040 | Full | Enterprise Gateway |
| ESPRESSObin v7 | Armada 3720 | Lite | Home/SMB Router |
| ESPRESSObin Ultra | Armada 3720 | Lite+ | Home with Wi-Fi |
| Raspberry Pi 400 | BCM2711 | Full | Maker Projects |
| VM x86_64 | Any | Full | Testing/Development |
| QEMU ARM64 | Emulated | Full | ARM testing on x86 |

---

## 🟣 MIND — Feature Overview

| Stack | Description | Modules |
|-------|-------------|---------|
| 🟠 **AUTH** | Authentication, ZeroTrust, MFA | auth, portal, users, nac |
| 🟡 **WALL** | Firewall, CrowdSec, WAF, IDS/IPS | crowdsec, waf, threats, ipblock |
| 🔴 **BOOT** | Deployment, provisioning | cloner, vault, vm, rezapp |
| 🟣 **MIND** | AI, behavioral analysis, DPI | dpi, netifyd, ai-insights, soc |
| 🟢 **ROOT** | System, CLI, hardening | core, hub, system, console |
| 🔵 **MESH** | Network, WireGuard, QoS | wireguard, haproxy, netmodes, turn |

**Total: 131 packages**

See [[MODULES-EN|Modules]] for complete module documentation.

---

## 🔵 MESH — Documentation

### Getting Started
- [[Live-USB-VirtualBox|VirtualBox Quick Start]] ⭐
- [[Live-USB]] — Bootable USB guide
- [[ARM-Installation]] — ARM boards & U-Boot ⚡
- [[QEMU-ARM64]] — ARM emulation on x86 🖥️

### Configuration
- [[Configuration]] — System configuration
- [[Troubleshooting]] — Common issues

### Reference
- [[MODULES-EN|Modules]] — All 125 modules
- [[API-Reference]] — REST API (2000+ endpoints)

---

## 🟡 WALL — Security Features

- **CrowdSec** — Community-driven IDS/IPS
- **WAF** — 300+ ModSecurity rules
- **nftables** — Default DROP policy
- **AI-Insights** — ML threat detection
- **IPBlock** — Automated blocklist management
- **MAC-Guard** — MAC address control

---

## Links

- [GitHub Repository](https://github.com/CyberMind-FR/secubox-deb)
- [Releases](https://github.com/CyberMind-FR/secubox-deb/releases)
- [Issues](https://github.com/CyberMind-FR/secubox-deb/issues)
- [CyberMind](https://cybermind.fr)

---

*© 2026 CyberMind · Notre-Dame-du-Cruet, Savoie*
