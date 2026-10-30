<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# MOCHAbin First Install with Tow-Boot

**[EN](MOCHAbin-Tow-Boot-Install)** | [FR](MOCHAbin-Tow-Boot-Install-FR) | **v3.0.0-alpha.12**

⚡ Start from a new MOCHAbin running the factory (Marvell) U-Boot, with a SecuBox image already written to the eMMC, and reach the first boot on Tow-Boot. If anything goes wrong: [[MOCHAbin-Recovery]].

Why Tow-Boot: the factory U-Boot starts a TFTP netboot by default instead of the eMMC. With Tow-Boot in the SPI flash, the board starts the SecuBox eMMC through `extlinux`, like our other MOCHAbin boxes.

---

## 🔴 Prerequisites

- Micro-USB console cable, **115200 8N1** (`screen /dev/ttyUSB0 115200`).
- A SecuBox MOCHAbin image already on the eMMC (see [[ARM-Installation]] or [[Netboot-Install]]); its first partition is FAT (`mmcblk0p1`).
- `Tow-Boot.spi.bin` (build: `board/mochabin/README.md`). It is **not** shipped in the SecuBox image: put it on a FAT USB key (or copy it yourself to `tow-boot/Tow-Boot.spi.bin` on partition 1 of the eMMC).
- No need to back up the factory U-Boot: the UART recovery ([[MOCHAbin-Recovery]]) can always reinstall a bootloader.

> 🔒 Never cut the power while the SPI is being written.

---

## 🔴 Step 1 — Jumpers on SPI

J17 L, J18 R, J19 L, J20 L, J21 R, J22 R (R = pins 1-2, L = pins 2-3). Power on and read the BootROM line on the console. It must say:

```
Booting from SPI NOR flash 1 (0x32)
```

Anything else (for example `eMMC 0 (0x2B)` or `NAND … (0x14)`): the jumpers are reversed or the board is placed the other way round; see [[MOCHAbin-Recovery]].

---

## 🔴 Step 2 — Stop the factory U-Boot

You have 2 seconds. Press **Enter** (not Ctrl-C) at `Hit any key to stop autoboot`. You get the `=>` prompt.

---

## 🔴 Step 3 — Load Tow-Boot into memory

From a FAT USB key (the factory U-Boot has no `scriptaddr`: use `loadaddr`):

```
usb start
load usb 0:1 $loadaddr Tow-Boot.spi.bin
```

If you copied the file to partition 1 of the eMMC yourself:

```
mmc dev 0
fatload mmc 0:1 $loadaddr tow-boot/Tow-Boot.spi.bin
```

`$filesize` now holds the size (the reference build is 1507632 bytes, 0x170130).

---

## 🔴 Step 4 — Write and verify the SPI

```
sf probe
```

It must print `SF: Detected w25q32 … total 4 MiB`. If it answers `unrecognized JEDEC id bytes: 00, 00, 00`, stop: see [[MOCHAbin-Recovery]].

```
sf erase 0 0x400000
sf write $loadaddr 0 $filesize
sf read 0x08000000 0 $filesize
cmp.b $loadaddr 0x08000000 $filesize
```

`cmp.b` must print `Total of N byte(s) were the same`. **Only then** continue. (`0x08000000` is a free RAM address, the one `board/mochabin/boot.cmd` uses for the kernel.)

---

## 🔴 Step 5 — First boot on Tow-Boot

```
reset
```

The BootROM line must still be `SPI NOR flash 1 (0x32)`, then Tow-Boot starts. At `Please press [ESCAPE] or [CTRL+C] to enter the boot menu.`:

- do nothing: Tow-Boot boots the SecuBox eMMC through `extlinux/extlinux.conf`;
- or press **ESC** for the menu (*Boot from eMMC*, *Firmware Console*, …).

Once Linux is up, continue with [[First-Boot-Premier-Pas]].

On the console Tow-Boot prints `mvpp2-N address not set` (no factory environment). We have not checked the effect on the Linux side.

---

## 🟢 Without Tow-Boot — boot the eMMC with the factory U-Boot

Validated on 2026-10-29 on a MOCHAbin with the factory Marvell U-Boot 2018.03 and a SecuBox image on the eMMC. The factory environment has `loadaddr=0x6000000`, no `scriptaddr`, `ramdisk_addr_r=-` and `ethact=mvpp2-0` (the SFP+ cage): its default addresses end in a `Synchronous Abort` or a boot without initrd, and the copper WAN is `mvpp2-2`. Stop the autoboot (**Enter**), then:

```
setenv kernel_addr_r 0x08000000
setenv fdt_addr_r 0x0c000000
setenv ramdisk_addr_r 0x0c100000
setenv ethact mvpp2-2
setenv autoload no
dhcp
mmc dev 0
fatload mmc 0:1 ${loadaddr} boot.scr
source ${loadaddr}
```

`dhcp` brings the copper WAN up before Linux (without it, the box lost its network on our bench). To keep this at every power-on:

```
setenv bootcmd 'setenv ethact mvpp2-2; dhcp; mmc dev 0; fatload mmc 0:1 ${loadaddr} boot.scr; source ${loadaddr}'
saveenv
```

(`kernel_addr_r`, `fdt_addr_r`, `ramdisk_addr_r` and `autoload` must have been set before `saveenv`.) A ready-made `fix-bootcmd` script doing exactly this is being added to the netboot (#3271).

---

## 🟣 Alternative — the `bubt` script (not validated)

The image is meant to carry `flash-tow-boot.scr` (source: `board/mochabin/flash-tow-boot.cmd`), which runs `bubt tow-boot/Tow-Boot.spi.bin spi mmc` then `reset`, with no verification step. We recommend the manual steps above, which verify before any power cut.

---

## Related

- [[MOCHAbin-Recovery]] — recovery by UART, jumpers, symptom table
- [[ARM-Installation]] · [[Netboot-Install]] · [[Hardware-Matrix]]

---

*© 2026 CyberMind · Notre-Dame-du-Cruet, Savoie*
