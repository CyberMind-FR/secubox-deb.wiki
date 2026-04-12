# Board Testing Feedback

Hardware test results and known issues for supported boards.

---

## x86_64 / AMD64

### VirtualBox

| Test | v1.6.5 | Notes |
|------|--------|-------|
| UEFI Boot | ✅ | GRUB menu OK |
| BIOS Boot | ✅ | Legacy supported |
| Kiosk Mode | ✅ | Chromium fullscreen |
| Network DHCP | ✅ | NAT adapter |
| Persistence | ✅ | Changes saved |
| USB Passthrough | ✅ | Works with extension pack |

**Known Issues:**
- VBoxVGA driver may cause display issues — use VMSVGA

### QEMU/KVM

| Test | v1.6.5 | Notes |
|------|--------|-------|
| UEFI Boot | ✅ | OVMF firmware |
| BIOS Boot | ✅ | SeaBIOS |
| Kiosk Mode | ✅ | virtio-gpu |
| Network | ✅ | virtio-net |
| Direct USB | ⚠️ | Requires usbip or passthrough |

### Bare Metal (Lenovo ThinkPad)

| Test | v1.6.5 | Notes |
|------|--------|-------|
| UEFI Boot | ✅ | Secure Boot disabled |
| Plymouth | ✅ | Animated splash |
| Kiosk Mode | ✅ | Intel HD graphics |
| Keyboard/Mouse | ✅ | libinput |
| WiFi | ⚠️ | Some cards need firmware |
| Ethernet | ✅ | Realtek/Intel OK |

---

## ARM64 Boards

### MOCHAbin (Armada 7040)

| Test | v1.6.5 | Notes |
|------|--------|-------|
| U-Boot | ✅ | mainline |
| Kernel 6.1 | ✅ | DTS upstream |
| 4x GbE | ✅ | All ports work |
| USB 3.0 | ✅ | Storage OK |
| PCIe | ⚠️ | Mini-PCIe slot tested |
| Console | ✅ | 115200 baud |

**Performance:** ~800 Mbps routing with DPI

### ESPRESSObin v7 (Armada 3720)

| Test | v1.6.5 | Notes |
|------|--------|-------|
| U-Boot | ✅ | 2019.02+ |
| Kernel 6.1 | ✅ | DTS patches |
| 3x GbE | ✅ | WAN + 2x LAN |
| USB 3.0 | ✅ | Boot from USB |
| eMMC | ✅ | 8GB onboard |
| 1GB RAM | ⚠️ | Use Lite profile |

**Performance:** ~400 Mbps routing

### ESPRESSObin Ultra

| Test | v1.6.5 | Notes |
|------|--------|-------|
| U-Boot | ✅ | Custom build |
| WiFi | ⚠️ | 88W8997 needs firmware |
| Bluetooth | ⚠️ | Experimental |
| MicroSD | ✅ | Boot OK |

### Raspberry Pi 400

| Test | v1.6.5 | Notes |
|------|--------|-------|
| Pi Firmware | ✅ | config.txt |
| Kernel 6.1 | ✅ | RPi kernel |
| Ethernet | ✅ | GbE |
| WiFi | ✅ | Built-in |
| USB Boot | ✅ | 3.0 ports |
| HDMI | ✅ | Kiosk output |

---

## Testing Checklist

### Basic Boot
- [ ] GRUB/U-Boot menu appears
- [ ] Plymouth splash displays
- [ ] Login prompt (console)
- [ ] Kiosk launches (GUI mode)

### Network
- [ ] DHCP obtains IP
- [ ] Static IP works
- [ ] Bridge mode functional
- [ ] DNS resolution OK

### Services
- [ ] nginx responds
- [ ] Portal login works
- [ ] SSH accessible
- [ ] API endpoints respond

### Persistence
- [ ] Changes survive reboot
- [ ] Logs persist
- [ ] User files saved

---

## Reporting Issues

1. Note exact board model and revision
2. Capture boot logs: `dmesg > boot.log`
3. Capture service status: `systemctl status secubox-*`
4. Open issue: [GitHub Issues](https://github.com/CyberMind-FR/secubox-deb/issues)

Include:
- Board model
- SecuBox version (`cat /etc/secubox/version`)
- Boot mode (UEFI/BIOS/U-Boot)
- Full error output
