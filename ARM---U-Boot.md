# ARM U-Boot Configuration

[English](ARM---U-Boot) | [Français](ARM---U-Boot-FR) | [中文](ARM---U-Boot-ZH)

This guide covers U-Boot bootloader configuration for SecuBox ARM boards.

## Overview

SecuBox ARM boards (MOCHAbin, ESPRESSObin) use U-Boot as the bootloader. Proper U-Boot configuration is essential for:

- Selecting boot device (eMMC, SD, USB, NVMe)
- Setting kernel parameters
- Network boot (TFTP)
- Recovery mode

## Serial Console Access

Connect to the board via serial console (115200 8N1):

```bash
# Linux
minicom -D /dev/ttyUSB0 -b 115200

# macOS
screen /dev/tty.usbserial-* 115200
```

Press any key during boot to interrupt and access U-Boot prompt.

## ESPRESSObin v7 U-Boot

### Default Environment

```
Marvell>> printenv
baudrate=115200
bootcmd=run bootcmd_mmc0
bootdelay=3
boot_targets=mmc0 usb0 pxe dhcp
```

### Boot from SD Card

```
Marvell>> setenv boot_targets "mmc0"
Marvell>> saveenv
Marvell>> reset
```

### Boot from eMMC (Ultra only)

```
Marvell>> setenv boot_targets "mmc1 mmc0"
Marvell>> saveenv
Marvell>> reset
```

### Boot from USB

```
Marvell>> setenv boot_targets "usb0 mmc0"
Marvell>> saveenv
Marvell>> reset
```

### Manual Boot (Troubleshooting)

```
Marvell>> usb start
Marvell>> load usb 0:1 $kernel_addr_r /boot/vmlinuz
Marvell>> load usb 0:1 $fdt_addr_r /boot/dtb/marvell/armada-3720-espressobin-v7.dtb
Marvell>> load usb 0:1 $ramdisk_addr_r /boot/initrd.img
Marvell>> setenv bootargs "root=/dev/sda2 rootfstype=ext4 console=ttyMV0,115200"
Marvell>> booti $kernel_addr_r $ramdisk_addr_r $fdt_addr_r
```

### Network Configuration

```
Marvell>> setenv ipaddr 192.168.1.100
Marvell>> setenv serverip 192.168.1.1
Marvell>> setenv gatewayip 192.168.1.1
Marvell>> saveenv
```

## MOCHAbin U-Boot

### Default Environment

```
Marvell>> printenv
baudrate=115200
bootcmd=run distro_bootcmd
boot_targets=mmc0 nvme0 usb0 pxe dhcp
```

### Boot from eMMC

```
Marvell>> setenv boot_targets "mmc0"
Marvell>> saveenv
Marvell>> reset
```

### Boot from NVMe

```
Marvell>> setenv boot_targets "nvme0 mmc0"
Marvell>> saveenv
Marvell>> reset
```

### Boot from USB

```
Marvell>> setenv boot_targets "usb0 mmc0"
Marvell>> saveenv
Marvell>> reset
```

## Common U-Boot Commands

| Command | Description |
|---------|-------------|
| `printenv` | Show all environment variables |
| `saveenv` | Save environment to flash |
| `reset` | Reboot the board |
| `mmc list` | List MMC devices |
| `usb start` | Initialize USB subsystem |
| `nvme scan` | Scan NVMe devices |
| `load <dev> <part> <addr> <file>` | Load file to memory |
| `booti <kernel> <initrd> <dtb>` | Boot ARM64 kernel |

## Boot Arguments

### Standard SecuBox Boot Args

```
root=/dev/mmcblk0p2 rootfstype=ext4 console=ttyMV0,115200 quiet
```

### Debug Boot Args

```
root=/dev/mmcblk0p2 rootfstype=ext4 console=ttyMV0,115200 debug loglevel=7
```

### Recovery Mode

```
root=/dev/mmcblk0p2 rootfstype=ext4 console=ttyMV0,115200 single
```

## Firmware Update

### ESPRESSObin

1. Download latest firmware from [Globalscale](https://globalscaletechnologies.com/product/espressobin/)

2. Flash via UART:
   ```
   Marvell>> bubt flash-image-espressobin-v7.bin spi uart
   ```

### MOCHAbin

1. Download latest firmware from [Globalscale](https://globalscaletechnologies.com/product/mochabin/)

2. Flash via USB:
   ```
   Marvell>> bubt flash-image-mochabin.bin spi usb
   ```

## Troubleshooting

### Board Won't Boot

1. Check serial console output
2. Interrupt boot, run `printenv`
3. Verify `boot_targets` is correct
4. Try manual boot commands

### "Bad Linux ARM64 Image magic!"

- Kernel image corrupted or wrong format
- Re-flash the SD card/eMMC

### "Unable to read file /boot/vmlinuz"

- Boot partition not found
- Check partition table: `mmc part`
- Verify filesystem: `ext4ls mmc 0:1 /boot/`

### Environment Corruption

Reset to defaults:
```
Marvell>> env default -a
Marvell>> saveenv
Marvell>> reset
```

## See Also

- [ARM Installation](ARM-Installation)
- [ESPRESSObin Guide](ESPRESSObin)
- [Hardware Deployment](Hardware)
- [Troubleshooting](Troubleshooting)
