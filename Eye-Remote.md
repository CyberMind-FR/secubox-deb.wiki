# SecuBox Eye Remote

The **SecuBox Eye Remote** is a multi-functional remote control device built on the RPi Zero W with HyperPixel 2.1 Round display (480x480px). It transforms a simple status dashboard into a powerful debugging and security tool.

## Overview

```
┌─────────────────────────────────────┐
│       ● SECUBOX EYE               │
│          NORMAL MODE                │
│                                     │
│         ╔═══════════╗               │
│         ║  14:32:07 ║               │
│         ║   NOMINAL ║               │
│         ╚═══════════╝               │
│                                     │
│   [AUTH]  [WALL]  [BOOT]           │
│   [MIND]  [ROOT]  [MESH]           │
│                                     │
│   ════════════════════              │
│    TEMP [████████░░] 44°C          │
└─────────────────────────────────────┘
        HyperPixel 2.1 Round
```

## USB Gadget Modes

The Eye Remote supports **5 operational modes** via USB OTG composite gadget:

| Command | Mode | Functions |
|---------|------|-----------|
| `start` | Normal | Network (ECM) + Serial |
| `flash` | Recovery | Bootable USB + Serial (U-Boot access) |
| `debug` | Debug | Network + Storage + Serial |
| `tty` | Keyboard | Virtual keyboard + Serial (automation) |
| `auth` | Eye Remote | FIDO/U2F HID + QR display (security key) |

### Smart Auto-Mode

The gadget service uses **auto-detection** by default:

```bash
# Auto-detect optimal mode at boot
secubox-otg-gadget.sh auto

# Set persistent mode (survives reboot)
secubox-otg-gadget.sh set-mode tty

# Clear persistent mode
secubox-otg-gadget.sh clear-mode
```

Detection priority:
1. Persistent mode from `/etc/secubox/gadget-mode`
2. Flash mode trigger file
3. TTY mode from command queue presence
4. Auth mode from state file
5. Default: Normal mode

## Hardware Requirements

| Component | Reference | Notes |
|-----------|-----------|-------|
| RPi Zero W | v1.1 or Zero 2 W | WiFi integrated |
| HyperPixel 2.1 Round | Pimoroni PIM578 | 480x480 capacitive touch |
| microSD | 8GB+ Class 10 | Endurance recommended |
| USB cable | Data-capable | **Must be DATA, not power-only** |

## Quick Start

### 1. Flash SD Card

```bash
cd secubox-deb/remote-ui/round

# Download RPi OS Lite (32-bit armhf required)
wget https://downloads.raspberrypi.com/raspios_lite_armhf/images/raspios_lite_armhf-2024-11-19/2024-11-19-raspios-bookworm-armhf-lite.img.xz

# Flash with USB OTG enabled
sudo ./install_zerow.sh \
    -d /dev/sdX \
    -i 2024-11-19-raspios-bookworm-armhf-lite.img.xz \
    -s "YourWiFi" \
    -p "YourPassword" \
    -k ~/.ssh/id_rsa.pub \
    -r  # Enable USB OTG
```

### 2. Connect Hardware

```
        ┌──────────────────────────┐
        │     HyperPixel Round     │
        │     [GPIO Header]        │
        └──────────┬───────────────┘
                   │
        ┌──────────┴───────────────┐
        │    Raspberry Pi Zero W   │
        │  [PWR]  [DATA]  [HDMI]   │
        │    ○      ●       ○      │
        │          ↑               │
        │   Connect USB here       │
        └──────────────────────────┘
```

**Important:** Connect USB to DATA port (middle), not PWR!

### 3. Deploy Dashboard

```bash
./deploy.sh -h 10.55.0.2 --api-url http://10.55.0.1:8000
```

## Mode Details

### Normal Mode

Standard monitoring mode with network and serial access.

- **ECM Network**: `10.55.0.2/30` (gadget) ↔ `10.55.0.1/30` (host)
- **Serial Console**: `/dev/ttyGS0` @ 115200 baud

### Flash Mode

Bootable USB recovery for eMMC flashing.

```bash
secubox-otg-gadget.sh flash /path/to/secubox-image.img
```

The target SecuBox boots from USB and can flash its eMMC.

### Debug Mode

Full debugging with network + mass storage for log export.

```bash
secubox-otg-gadget.sh debug
```

Exported to USB storage:
- `/var/log/secubox/`
- `/etc/secubox/`
- Runtime state

### TTY Mode

Virtual HID keyboard for U-Boot automation.

```bash
# Enter TTY mode
secubox-otg-gadget.sh tty

# Send commands
secubox-hid-keyboard.sh cmd 'printenv'
secubox-hid-keyboard.sh cmd 'setenv bootcmd run bootusb'
secubox-hid-keyboard.sh cmd 'saveenv'
secubox-hid-keyboard.sh cmd 'boot'

# Process command queue
secubox-hid-keyboard.sh queue /run/secubox-cmd-queue
```

### Auth Mode (Eye Remote)

FIDO2/U2F security key with QR display.

```bash
secubox-otg-gadget.sh auth
```

- Hardware security key for SSH/WebAuthn
- QR code display for backup codes
- Touch-to-approve authentication

## Network Configuration

| Interface | IP Address | Device |
|-----------|------------|--------|
| SecuBox Host | 10.55.0.1/30 | `secubox-round` |
| Eye Remote | 10.55.0.2/30 | `usb0` |

## Status Files

| File | Purpose |
|------|---------|
| `/run/secubox-gadget-status.json` | Current mode and state |
| `/run/secubox-cmd-queue` | TTY mode command queue |
| `/run/secubox-auth-state.json` | Auth mode challenge state |
| `/etc/secubox/gadget-mode` | Persistent mode setting |

## Round UI Mode Selector

The dashboard includes a touch-friendly mode selector at the top center:

1. Tap the mode badge to open selector
2. Choose new mode
3. Mode switches via API or local script
4. Badge updates with mode color

## x64 Live Boot Support

The Eye Remote dashboard also runs on x64 systems:

```bash
# Build live USB with Eye Remote
./image/build-live-usb.sh --profile x64-live --eye-remote

# Test in VM
qemu-system-x86_64 -m 2G -cdrom secubox-eye-live.iso
```

## Troubleshooting

### USB Not Detected

1. Verify using DATA port, not PWR
2. Check USB cable supports data
3. Run `dmesg | grep -i cdc` on host

### Mode Switch Fails

```bash
# Check status
secubox-otg-gadget.sh status

# Force restart
sudo secubox-otg-gadget.sh restart

# View logs
journalctl -u secubox-otg-gadget -f
```

### Display Black

```bash
# Check HyperPixel overlay
cat /boot/firmware/config.txt | grep hyperpixel

# Check DRM
ls -la /dev/dri/
```

## Related Documentation

- [README](https://github.com/CyberMind-FR/secubox-deb/blob/master/remote-ui/round/README.md)
- [Technical Wiki](https://github.com/CyberMind-FR/secubox-deb/blob/master/remote-ui/round/WIKI.md)
- [Roadmap](https://github.com/CyberMind-FR/secubox-deb/blob/master/remote-ui/round/ROADMAP.md)
- [Issue #30](https://github.com/CyberMind-FR/secubox-deb/issues/30)

---

*SecuBox Eye Remote v1.8.0 — CyberMind*
