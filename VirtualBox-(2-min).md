# SecuBox on VirtualBox (2 Minutes)

[English](VirtualBox-(2-min)) | [Français](VirtualBox-(2-min)-FR) | [中文](VirtualBox-(2-min)-ZH)

Get SecuBox running in VirtualBox in under 2 minutes.

## Quick Start

### 1. Download Image (30 sec)

```bash
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-vm-x64-bookworm.img.gz
gunzip secubox-vm-x64-bookworm.img.gz
```

### 2. Convert to VDI (15 sec)

```bash
VBoxManage convertfromraw secubox-vm-x64-bookworm.img secubox.vdi --format VDI
```

### 3. Create VM (45 sec)

```bash
# Create VM
VBoxManage createvm --name "SecuBox" --ostype Debian_64 --register

# Configure resources
VBoxManage modifyvm "SecuBox" \
  --memory 2048 \
  --cpus 2 \
  --nic1 nat \
  --natpf1 "ssh,tcp,,2222,,22" \
  --natpf1 "https,tcp,,8443,,443"

# Add storage
VBoxManage storagectl "SecuBox" --name "SATA" --add sata
VBoxManage storageattach "SecuBox" --storagectl "SATA" --port 0 --device 0 --type hdd --medium secubox.vdi

# Enable EFI
VBoxManage modifyvm "SecuBox" --firmware efi
```

### 4. Start (15 sec)

```bash
VBoxManage startvm "SecuBox"
```

Or open VirtualBox GUI and click Start.

## Access SecuBox

### SSH Access

```bash
ssh -p 2222 root@localhost
# Password: secubox
```

### Web UI

Open in browser: https://localhost:8443

- Username: `admin`
- Password: `admin`

## GUI Method

If you prefer the GUI:

1. **File → Import Appliance** (or create new VM)
2. **Name**: SecuBox
3. **Type**: Linux
4. **Version**: Debian (64-bit)
5. **RAM**: 2048 MB
6. **Hard Disk**: Use existing → select `secubox.vdi`
7. **Network**: NAT with port forwarding:
   - SSH: Host 2222 → Guest 22
   - HTTPS: Host 8443 → Guest 443

## Recommended Settings

| Setting | Value |
|---------|-------|
| RAM | 2-4 GB |
| CPUs | 2+ |
| Disk | 8 GB+ |
| Network | NAT or Bridged |
| Firmware | EFI |

## Network Modes

### NAT (Default)
- SecuBox isolated from host network
- Use port forwarding for access
- Good for testing

### Bridged
- SecuBox gets IP from your network
- Acts as real network device
- Good for firewall testing

```bash
VBoxManage modifyvm "SecuBox" --nic1 bridged --bridgeadapter1 "eth0"
```

### Internal Network
- Multiple VMs can communicate
- Isolated from host
- Good for lab environments

## Troubleshooting

### VM Won't Boot

Enable EFI:
```bash
VBoxManage modifyvm "SecuBox" --firmware efi
```

### No Network

Check adapter type:
```bash
VBoxManage modifyvm "SecuBox" --nictype1 virtio
```

### Slow Performance

Enable VT-x/AMD-V:
```bash
VBoxManage modifyvm "SecuBox" --nested-hw-virt on
```

## Live USB Alternative

For quick testing without conversion:

```bash
# Download Live USB image
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-live-amd64-bookworm.img.gz
gunzip secubox-live-amd64-bookworm.img.gz

# Convert and use
VBoxManage convertfromraw secubox-live-amd64-bookworm.img secubox-live.vdi --format VDI
```

See [Live USB VirtualBox Guide](Live-USB-VirtualBox) for detailed instructions.

## See Also

- [Installation Guide](Installation)
- [Live USB Guide](Live-USB)
- [Hardware Deployment](Hardware)
