<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# Installation Guide

[Francais](Installation-FR) | [Deutsch](Installation-DE) | [中文](Installation-ZH)

🔴 **BOOT** — deployment and provisioning

**What it is for.** Pick the right way to put SecuBox on a machine: a live USB stick to try it, a headless installer to dedicate a PC, a ready-made image for a board, a virtual machine, or the APT repository on an existing Debian. SecuBox runs on **Debian 13 (Trixie)** since alpha 9 (see [[Trixie]]).

> **Beta.** The current release is `v3.0.0-beta.2` (December 2026). Run it on a spare machine, not on the link your household depends on. Fastest try, no clone: [[Essayer-dans-VirtualBox]].

## Which path?

| I want to... | Take | Page |
|---|---|---|
| Try SecuBox on a PC without touching its disk | Live image `secubox-live-amd64-trixie.img.gz` on a USB stick | [[Live-USB]] |
| Dedicate an x86-64 PC, no screen, no keyboard | Installer `secubox-installer-amd64-trixie` (writes to the **first disk**) | below |
| Run it in a VM (lab, demo) | `secubox-vbox.sh` / `.ps1` (one command, no clone), or a VM image | [[Essayer-dans-VirtualBox]], [[Live-USB-VirtualBox]], [[Live-USB-QEMU]] |
| Use a board (Raspberry Pi, MOCHAbin, ESPRESSObin) | Board image | [[ARM-Installation]] |
| Add SecuBox to an existing Debian 13 | APT repository | below |
| Ship boxes that set themselves up | Prepared image + Auto-Load | [[Auto-Load]] |

## Release assets (beta.2)

Image names follow `secubox-<profile>-<board>-<suite>`; profiles in images are `minimal`, `mobile` and `lite`. Always check the release page for what a given release ships.

| Target | Asset |
|---|---|
| x86-64 installer (USB stick or ISO) | `secubox-installer-amd64-trixie.img.gz`, `.iso.gz` |
| x86-64 live USB | `secubox-live-amd64-trixie.img.gz` |
| VM x64 (VirtualBox, QEMU) | `secubox-{minimal,mobile}-vm-x64-trixie.img.gz`, `secubox-lite-vm-x64-trixie.img.xz` |
| VM arm64 (QEMU, UTM) | `secubox-{minimal,mobile,lite}-vm-arm64-trixie.img.gz` |
| Raspberry Pi 4 / 400 | `secubox-{minimal,mobile,lite}-rpi-arm64-trixie.img.gz`, 7" screen: `secubox-mobile-rpi4-dsi-arm64-trixie.img.gz` |
| MOCHAbin | `secubox-{minimal,mobile,lite}-mochabin-trixie.img.gz`, live: `secubox-mochabin-live-usb.img.gz` |
| ESPRESSObin v7 | `secubox-{minimal,mobile}-espressobin-v7-trixie.img.xz`, live: `secubox-espressobin-v7-live-usb.img.gz` |
| ESPRESSObin Ultra | `secubox-{minimal,mobile,lite}-espressobin-ultra-trixie.img.xz` |
| VirtualBox one-command launcher | `secubox-vbox.sh` (Linux, macOS Intel), `secubox-vbox.ps1` (Windows) |
| Other helper scripts | `create-vbox-vm.sh`, `create-qemu-arm64-vm.sh` |
| Checksums | `SHA256SUMS`, `SHA256SUMS.installer` |

Large images are cut into parts of at most 1900 MB. Join them, then decompress:

```bash
cat secubox-full-vm-x64-trixie.img.gz.part* > secubox-full-vm-x64-trixie.img.gz
gunzip secubox-full-vm-x64-trixie.img.gz
```

### Verify before flashing

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## Flash an image with `dd`

Works for any `.img.gz` (live, board images). Replace `/dev/sdX` by your USB stick or SD card, **after** checking with `lsblk`: everything on that device is erased.

```bash
lsblk
zcat secubox-live-amd64-trixie.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
sync
```

On Windows, extract the `.img` and write it with a tool such as Rufus or balenaEtcher. An `.img.xz` is read with `xzcat` instead of `zcat`. Details for the live stick: [[Live-USB]].

## Headless installer (x86-64)

`secubox-installer-amd64-trixie` boots, then installs SecuBox on the **first suitable disk** with no screen and no keyboard. Write the `.img.gz` to a USB stick with `dd` (above), or use the `.iso.gz` image file.

> **It erases that disk.** The installer picks the first internal, non-removable disk in this order: `/dev/nvme0n1`, `/dev/sda`, `/dev/vda`, `/dev/xvda`, skipping the disk it booted from. With no terminal attached it waits 5 seconds and goes on without asking. Disconnect any disk you want to keep before booting it.

1. Boot the stick in UEFI or BIOS mode.
2. In the GRUB menu choose **SecuBox Install (Headless Auto-Install)**. The other entries are the live system (default, 10 s timeout), no persistence, to RAM, safe mode and debug shells.
3. The machine partitions the disk (EFI, root, data), copies the system and reboots. Remove the stick when it restarts.
4. Reach the web UI (see "First boot").

An interactive run (with a confirmation prompt) is also possible from the live system: `sudo secubox-installer`. The live image has a disk installer too (boot entry "Install SecuBox to Disk", which lists the disks and lets you choose).

## Virtual machine

The fastest path, **no clone needed**: one script downloads the image from the latest release, checks its SHA256 and boots it in VirtualBox ([[Essayer-dans-VirtualBox]]).

```bash
# Linux, macOS Intel
curl -fsSLO https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-vbox.sh
bash secubox-vbox.sh test            # ready image (minimal); "install" boots the installer
```

```powershell
# Windows
Invoke-WebRequest https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-vbox.ps1 -OutFile secubox-vbox.ps1
powershell -ExecutionPolicy Bypass -File .\secubox-vbox.ps1 test
```

Then open `https://127.0.0.1:9443` and log in with `admin` / `secubox` (change it at first login); SSH on port 2222.

From a clone of the repository (live image helper):

```bash
git clone https://github.com/CyberMind-FR/secubox-deb.git
cd secubox-deb
./image/create-vbox-vm.sh --download        # latest release, creates and boots the VM
```

Useful options: `--download <tag>` (for example `v3.0.0-beta.2`), `--name`, `--memory` (default 4096 MB), `--cpus` (default 4), `--bridge <host interface>` (bridged instead of NAT), `--headless`, `--no-start`, `--force`. In NAT mode the host forwards `2222 -> 22` (SSH), `9443 -> 443` (HTTPS) and `8080 -> 80` (HTTP).

VirtualBox only runs amd64 images; ARM64 images go through QEMU (`create-qemu-arm64-vm.sh`, see [[QEMU-ARM64]]). Step-by-step pages: [[Live-USB-VirtualBox]], [[Live-USB-QEMU]], [[VirtualBox-Setup]].

## APT repository (existing Debian 13)

```bash
curl -fsSL https://apt.secubox.in/install.sh | sudo bash
sudo apt install secubox-lite      # or secubox-isp, secubox-full
```

Manual setup: put the repository key in a keyring and declare the `trixie` suite (arm64 and amd64 are published):

```bash
curl -fsSL https://apt.secubox.in/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/secubox-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/secubox-archive-keyring.gpg] https://apt.secubox.in trixie main" \
  | sudo tee /etc/apt/sources.list.d/secubox.list
sudo apt update
sudo apt install secubox-full
```

The `bookworm` suite no longer evolves.

## Profiles

| Metapackage | For | Typical machine |
|---|---|---|
| `secubox-lite` | protection only: firewall, WAF, DPI, ad blocking, filtering, threat detection, WireGuard | ESPRESSObin, 2 GB |
| `secubox-isp` | lite + routing, QoS, certificates, Tor, mesh, supervision, simple hosting | Raspberry Pi 400, MOCHAbin, x86 PC, 4 GB and up |
| `secubox-full` | isp + every module of the reference box | MOCHAbin, x86 PC, 8 GB and up |

Full composition: [[Profils]]. On an ESPRESSObin, `secubox-install-emmc` copies the running system from the microSD to the eMMC and refuses clearly if it does not fit.

## First boot

1. Open `https://<box address>/` (for a VirtualBox NAT VM: `https://localhost:9443`). The certificate is self-signed: check that the name or address is the one of the machine you just installed before accepting it.
2. Log in as `admin`. The bootstrap password is `secubox`, unless a `/boot/admin_password` file was supplied before the first boot; the account is marked to force a change at first login. Choose a long, unique passphrase.
3. A new box starts the **first-boot wizard** (name, clock, administrator, network, profile, mesh, updates): [[First-Boot-Premier-Pas]].
4. Set the time zone and host name, replace the bootstrap certificate before any network exposure, and take a first snapshot.

If you lose access on the console: `sudo secubox-passwd` resets the portal account.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| RAM | 2 GB (`lite`) | 4 GB (`isp`), 8 GB (`full`) |
| Storage | 32 GB for a PC or VM | 80 GB SSD/NVMe |
| CPU | ARM64 or x86-64, 2 cores | 4 cores |
| Firmware (PC) | UEFI or BIOS | UEFI |
| Base | Debian 13 (Trixie), systemd, Python 3.13 | |

## See also

- [[Live-USB]] - try without installing
- [[Trixie]] - the Debian 13 base and the 12 to 13 upgrade
- [[Auto-Load]] - boxes that set themselves up
- [[First-Boot-Premier-Pas]] - the first-boot wizard
- [[Netboot-Install]] - install over the network
- [[ARM-Installation]] - boards and U-Boot
- [[Configuration]] - system setup
- [[Troubleshooting]]
