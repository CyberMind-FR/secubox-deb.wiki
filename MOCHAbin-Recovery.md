<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# MOCHAbin Recovery

**[EN](MOCHAbin-Recovery)** | [FR](MOCHAbin-Recovery-FR) | **v3.0.0-alpha.12**

⚡ Bring a MOCHAbin (GlobalScale, Marvell Armada 7040) back to life when it no longer boots: UART recovery, Tow-Boot menu, rewriting the SPI flash. Validated on a real board on 2026-10-29. First install: [[MOCHAbin-Tow-Boot-Install]].

---

## 🔴 What you need

- The micro-USB console cable (serial, **115200 8N1**), e.g. `screen /dev/ttyUSB0 115200`.
- `Tow-Boot.spi.bin` (build: see `board/mochabin/README.md`, output in `tools/Tow-Boot/output/`).
- On the PC: the `mvebu64boot` tool (GPLv3).
- A FAT-formatted USB key holding `Tow-Boot.spi.bin` (to rewrite the SPI).

> 🔒 Never cut the power during a transfer or a flash write.

---

## 🔴 Step 1 — Boot jumpers (J17 to J22)

R = pins 1-2, L = pins 2-3.

| Boot source | BootROM code | J17 | J18 | J19 | J20 | J21 | J22 |
|-------------|--------------|-----|-----|-----|-----|-----|-----|
| SPI NOR | 0x32 | L | R | L | L | R | R |
| eMMC | 0x2B | R | R | L | R | L | R |

From a correctly read eMMC position, going to SPI means toggling **J17, J20 and J21**.

**Always check the BootROM line on the serial console**, whatever the jumpers look like:

| Line | Meaning |
|------|---------|
| `Booting from SPI NOR flash 1 (0x32)` | SPI |
| `Booting from eMMC 0 (0x2B)` | eMMC |
| `Booting from NFC NAND flash 0 (0x14)` | NAND position. The board has no NAND: the BootROM fails four times then prints `Trying Uart..`. This is the most reliable position for a UART recovery, because it touches neither the SPI nor the eMMC. |

Pitfalls:

- A board placed the other way round makes **all** jumpers read upside down.
- If the value read is the bitwise inverse of the one you wanted (0x14 instead of 0x2B), every jumper is reversed.

---

## 🔴 Step 2 — UART recovery

1. Put the board in a position that ends in `Trying Uart..` (NAND position, or an unreadable SPI/eMMC after four failures).
2. On the PC, **before powering the board**, start (the tool uses the serial port: close your terminal program first):

```bash
mvebu64boot -b Tow-Boot.spi.bin /dev/ttyUSB0
```

3. Power the board. The BootROM prints `Trying Uart..` and the transfer starts: a 385 KB preamble, then the 1.1 MB bootloader. It takes about **3 minutes**. **Do not cut the power.**
4. On some boards the transfer breaks halfway (`BootROM rejected it` / `did not respond`). Run the command again: the BootROM goes back to waiting on UART by itself.
5. Tow-Boot now runs **in memory** only. Nothing is written yet.

---

## 🔴 Step 3 — Tow-Boot menu and firmware console

At `Please press [ESCAPE] or [CTRL+C] to enter the boot menu.` press **ESC**. Ctrl-C did not stop the automatic boot.

Menu entries: Boot from SD, Boot from eMMC, Boot from USB, Boot from (scsi0), Boot from PXE, Boot from DHCP, Rescan USB, **Firmware Console**, Reboot, Shutdown.

*Firmware Console* gives the `=>` prompt. `run menucmd` goes back to the menu.

---

## 🔴 Step 4 — Rewrite the SPI flash from `=>`

```
sf probe
```

It must print `SF: Detected w25q32 … total 4 MiB`. If not, see the table below.

Load the image into memory from the USB key:

```
usb start
load usb 0:1 $loadaddr Tow-Boot.spi.bin
```

(Or from partition 1 of the eMMC with `fatload mmc 0:1 $loadaddr tow-boot/Tow-Boot.spi.bin` if you copied it there (it is not shipped in the image), see `board/mochabin/flash-tow-boot.cmd`.)

Erase, write, then **verify**:

```
sf erase 0 0x400000
sf write $loadaddr 0 $filesize
sf read 0x08000000 0 $filesize
cmp.b $loadaddr 0x08000000 $filesize
```

`cmp.b` must print `Total of N byte(s) were the same`. **Only then** power off. Put the jumpers on SPI (0x32), check the BootROM line, and boot.

---

## 🟣 Variant — eMMC boot0 (to try, not guaranteed)

From `=>`, with `Tow-Boot.mmcboot.bin` on the USB key (form taken from `board/mochabin/README.md`):

```
usb start
load usb 0:1 $loadaddr Tow-Boot.mmcboot.bin
mmc dev 0 1
mmc write $loadaddr 0 0xb80
mmc bootbus 0 1 0 0
mmc partconf 0 1 1 0
```

Read it back with `mmc read` and compare with `cmp.b` before resetting, then use the eMMC jumper position (0x2B). **Some boards have a BootROM that cannot read the eMMC** (`EMMC - Error interrupt: 00018000`, `Failed 00000061`, `failed reading from boot position`): this is not a guaranteed way out. Prefer the SPI.

---

## 🟢 Symptom → cause → what to do

| Symptom | Cause | What to do |
|---------|-------|------------|
| Nothing on the console | Wrong port, cable or speed | Micro-USB console, 115200 8N1 |
| `Booting from NFC NAND flash 0 (0x14)`, four failures, `Trying Uart..` | NAND position (no NAND on the board), or all jumpers reversed if you wanted eMMC | UART recovery (step 2); to boot from SPI/eMMC fix the jumpers |
| Code read = inverse of the wanted one | Jumpers reversed, or board placed the other way round | Reverse all jumpers; check the BootROM line |
| `Booting from SPI NOR flash 1 (0x32)` then `Error: Recieved exception number 4` and `Failed boot attempt` | SPI content unreadable | UART recovery, then rewrite the SPI (step 4) |
| `EMMC - Error interrupt: 00018000`, `Failed 00000061`, `failed reading from boot position` | This board's BootROM cannot read the eMMC | Boot from SPI, or UART |
| `mvebu64boot`: `BootROM rejected it` / `did not respond` | Transfer broken midway | Run the command again; the BootROM waits on UART again |
| `sf probe`: `unrecognized JEDEC id bytes: 00, 00, 00` | Faulty or intermittent SPI chip. On the test board it answered only after a real 10 s power cut, and went mute again after a failed read | Replace the W25Q32 (SOIC-8, any SPI NOR of 4 MiB or more); meanwhile use UART each time |
| `cmp.b` reports a difference | Bad write or unreliable chip | Do not power off; erase and write again, check `sf probe` |
| Ctrl-C does not stop the boot | Tow-Boot ignores it here | Press ESC |
| Factory U-Boot starts a TFTP netboot instead of the eMMC | Factory default boot command | Install Tow-Boot in the SPI ([[MOCHAbin-Tow-Boot-Install]]) |
| `scriptaddr` unknown in factory U-Boot | The variable does not exist there | Use `loadaddr` |
| `mvpp2-N address not set` on the console | Tow-Boot without factory environment | Informational; we have not checked the effect on the Linux side |

---

## Related

- [[MOCHAbin-Tow-Boot-Install]] — first install with Tow-Boot
- [[ARM-Installation]] — general ARM installation
- [[Netboot-Install]] — MOCHAbin netboot

---

*© 2026 CyberMind · Notre-Dame-du-Cruet, Savoie*
