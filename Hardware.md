# Hardware Deployment Guide

[English](Hardware) | [Français](Hardware-FR) | [中文](Hardware-ZH)

This guide covers deploying SecuBox on supported hardware platforms.

## Supported Hardware

### Tier 1 - Primary Platforms

| Board | SoC | RAM | Storage | Network | Status |
|-------|-----|-----|---------|---------|--------|
| **MOCHAbin** | Armada 7040 | 4-8GB | eMMC/SD/NVMe | 4x GbE + SFP+ | Production |
| **ESPRESSObin v7** | Armada 3720 | 1-2GB | eMMC/SD | 3x GbE | Production |
| **ESPRESSObin Ultra** | Armada 3720 | 1-4GB | eMMC/SD/SATA | 3x GbE | Production |

### Tier 2 - Community Supported

| Board | SoC | RAM | Network | Status |
|-------|-----|-----|---------|--------|
| **Raspberry Pi 400** | BCM2711 | 4GB | 1x GbE + WiFi | Beta |
| **Raspberry Pi 4** | BCM2711 | 2-8GB | 1x GbE + WiFi | Beta |

### Tier 3 - Virtual Machines

| Platform | Architecture | Status |
|----------|--------------|--------|
| **VirtualBox** | x86_64 | Production |
| **QEMU/KVM** | x86_64/arm64 | Production |
| **VMware** | x86_64 | Community |

## MOCHAbin Deployment

The MOCHAbin is the recommended platform for production deployments.

### Specifications

- **CPU**: Marvell Armada 7040 (4x Cortex-A72 @ 1.4GHz)
- **RAM**: 4GB or 8GB DDR4
- **Storage**: 8GB eMMC, microSD, M.2 NVMe slot
- **Network**: 4x Gigabit Ethernet, 1x 10GbE SFP+
- **USB**: 2x USB 3.0
- **Power**: 12V DC

### Installation

1. **Download Image**
   ```bash
   wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-mochabin-bookworm.img.gz
   ```

2. **Flash to eMMC**
   ```bash
   # Boot from SD card first, then flash to eMMC
   gunzip -c secubox-mochabin-bookworm.img.gz | sudo dd of=/dev/mmcblk0 bs=4M status=progress
   ```

3. **Network Configuration**
   - `eth0`: WAN (DHCP client)
   - `eth1`: LAN (192.168.1.1/24)
   - `eth2-3`: Available for bridging/VLANs

### Boot Options

- **eMMC**: Default, fastest boot
- **SD Card**: Recovery/testing
- **NVMe**: High-performance storage
- **USB**: Live system

## ESPRESSObin Deployment

The ESPRESSObin is ideal for home/SOHO deployments.

### Specifications (v7)

- **CPU**: Marvell Armada 3720 (2x Cortex-A53 @ 1.2GHz)
- **RAM**: 1GB or 2GB DDR4
- **Storage**: 8GB eMMC (Ultra only), microSD
- **Network**: 1x WAN + 2x LAN (Topaz switch)
- **USB**: 1x USB 3.0, 1x USB 2.0

### Installation

1. **Download Image**
   ```bash
   wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-espressobin-v7-bookworm.img.gz
   ```

2. **Flash to SD Card**
   ```bash
   gunzip -c secubox-espressobin-v7-bookworm.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
   ```

3. **Configure U-Boot** (first boot only)

   Connect via serial (115200 8N1) and set boot device:
   ```
   setenv boot_targets "mmc0 usb0"
   saveenv
   reset
   ```

### Network Ports

| Port | Label | Default Role |
|------|-------|--------------|
| WAN | eth0 | Internet uplink |
| LAN1 | lan0 | 192.168.1.1/24 |
| LAN2 | lan1 | Bridged to LAN1 |

## Raspberry Pi Deployment

For testing and lightweight deployments.

### Requirements

- Raspberry Pi 4 or 400
- USB 3.0 drive (32GB+) or microSD
- Ethernet connection (WiFi not recommended for firewall)

### Installation

```bash
# Download RPi image
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-rpi-arm64-bookworm.img.gz

# Flash to USB drive
gunzip -c secubox-rpi-arm64-bookworm.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
```

### Boot Menu

On boot, press a key to access the boot menu:

1. **Normal** - Standard boot
2. **Kiosk** - GUI dashboard mode
3. **Console** - Text-only administration
4. **Bridge** - Transparent bridge mode
5. **Minimal** - Reduced services

## Network Architecture

### Typical Deployment

```
Internet
    │
    ▼
┌─────────┐
│ Modem   │
└────┬────┘
     │ WAN
┌────┴────────────────┐
│     SecuBox         │
│  ┌──────────────┐   │
│  │   nftables   │   │
│  │   HAProxy    │   │
│  │   CrowdSec   │   │
│  └──────────────┘   │
└────┬───────┬────────┘
     │ LAN1  │ LAN2
     ▼       ▼
  Servers  Clients
```

### Interface Naming

| Board | WAN | LAN | Additional |
|-------|-----|-----|------------|
| MOCHAbin | eth0 | eth1 | eth2, eth3, sfp0 |
| ESPRESSObin | eth0 | lan0 | lan1 |
| Raspberry Pi | eth0 | - | wlan0 (management) |

## Power Requirements

| Board | Voltage | Current | Connector |
|-------|---------|---------|-----------|
| MOCHAbin | 12V DC | 3A | Barrel jack |
| ESPRESSObin | 12V DC | 2A | Barrel jack |
| Raspberry Pi | 5V DC | 3A | USB-C |

Use quality power supplies to avoid instability.

## Serial Console

All ARM boards support serial console for recovery:

| Board | Baud Rate | TX/RX/GND |
|-------|-----------|-----------|
| MOCHAbin | 115200 | J10 header |
| ESPRESSObin | 115200 | J3 header |
| Raspberry Pi | 115200 | GPIO 14/15 |

```bash
# Connect with minicom
minicom -D /dev/ttyUSB0 -b 115200
```

## See Also

- [Installation Guide](Installation)
- [ARM Installation](ARM-Installation)
- [ESPRESSObin Guide](ESPRESSObin)
- [Build from Source](Building)
- [Troubleshooting](Troubleshooting)
