# Building SecuBox from Source

[English](Building) | [Français](Building-FR) | [中文](Building-ZH)

This guide explains how to build SecuBox packages and images from source.

## Prerequisites

### Build Host Requirements

- **OS**: Debian 12 (Bookworm) or Ubuntu 22.04+
- **Architecture**: amd64 (cross-compiles to arm64)
- **RAM**: 8GB minimum, 16GB recommended
- **Disk**: 50GB free space

### Required Packages

```bash
sudo apt update
sudo apt install -y \
  build-essential devscripts debhelper dh-python \
  debootstrap qemu-user-static binfmt-support \
  parted dosfstools e2fsprogs rsync \
  git curl wget python3-pip
```

## Clone the Repository

```bash
git clone https://github.com/CyberMind-FR/secubox-deb.git
cd secubox-deb
```

## Building Packages

### Build All Packages

```bash
# Build all SecuBox .deb packages
./scripts/build-all-packages.sh
```

### Build a Single Package

```bash
cd packages/secubox-hub
dpkg-buildpackage -us -uc -b
```

### Cross-compile for ARM64

```bash
cd packages/secubox-hub
dpkg-buildpackage -a arm64 --host-arch arm64 -us -uc -b
```

Output packages are placed in `output/debs/`.

## Building Images

### Build for a Specific Board

```bash
# MOCHAbin (Armada 7040)
sudo bash image/build-image.sh --board mochabin --out output/

# ESPRESSObin v7 (Armada 3720)
sudo bash image/build-image.sh --board espressobin-v7 --out output/

# Raspberry Pi 400
sudo bash image/build-rpi-usb.sh --out output/

# Virtual Machine (x64)
sudo bash image/build-image.sh --board vm-x64 --out output/
```

### Build Live USB

```bash
sudo bash image/build-live-usb.sh --slipstream --out output/
```

### Build with Slipstream

Include pre-built packages in the image:

```bash
# First, build packages
./scripts/build-all-packages.sh

# Then build image with --slipstream
sudo bash image/build-image.sh --board mochabin --slipstream --out output/
```

## Output Files

| File | Description |
|------|-------------|
| `secubox-<board>-bookworm.img.gz` | Compressed flashable image |
| `secubox-live-amd64-bookworm.img.gz` | Live USB image |
| `output/debs/*.deb` | Individual packages |

## CI/CD

GitHub Actions automatically builds:

- **On push**: All packages
- **On tag `v*`**: Packages + images + release

See `.github/workflows/` for workflow definitions.

## Troubleshooting

### QEMU binfmt issues

```bash
# Re-register ARM64 binfmt
sudo update-binfmts --enable qemu-aarch64
```

### Disk space

```bash
# Clean old builds
sudo rm -rf /tmp/secubox-* output/*.img
```

### Permission errors

```bash
# Ensure proper permissions
sudo chown -R $(id -u):$(id -g) output/
```

## See Also

- [Installation Guide](Installation)
- [Hardware Deployment](Hardware)
- [ARM Installation](ARM-Installation)
