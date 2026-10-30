<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# Première installation d'une MOCHAbin avec Tow-Boot

[EN](MOCHAbin-Tow-Boot-Install) | **[FR](MOCHAbin-Tow-Boot-Install-FR)** | **v3.0.0-alpha.12**

⚡ Partir d'une MOCHAbin neuve en U-Boot d'usine (Marvell), avec une image SecuBox déjà écrite sur l'eMMC, et aller jusqu'au premier démarrage sur Tow-Boot. En cas de problème : [[MOCHAbin-Recovery-FR]].

Pourquoi Tow-Boot : le U-Boot d'usine part en TFTP (netboot) au lieu de l'eMMC. Avec Tow-Boot dans la SPI, la carte démarre l'eMMC SecuBox par `extlinux`, comme nos autres MOCHAbin.

---

## 🔴 Prérequis

- Câble console micro-USB, **115200 8N1** (`screen /dev/ttyUSB0 115200`).
- Une image SecuBox MOCHAbin déjà sur l'eMMC (voir [[ARM-Installation-FR]] ou [[Netboot-Install]]) ; sa première partition est en FAT (`mmcblk0p1`).
- `Tow-Boot.spi.bin` (compilation : `board/mochabin/README.md`). Il n'est **pas** livré dans l'image SecuBox : mettez-le sur une clé USB en FAT (ou copiez-le vous-même dans `tow-boot/Tow-Boot.spi.bin` sur la partition 1 de l'eMMC).
- Inutile de sauvegarder le U-Boot d'usine : la récupération par UART ([[MOCHAbin-Recovery-FR]]) sait toujours réinstaller un chargeur.

> 🔒 Ne jamais couper l'alimentation pendant l'écriture de la SPI.

---

## 🔴 Étape 1 — Cavaliers en SPI

J17 L, J18 R, J19 L, J20 L, J21 R, J22 R (R = broches 1-2, L = broches 2-3). Mettez sous tension et lisez la ligne du BootROM sur la console. Elle doit dire :

```
Booting from SPI NOR flash 1 (0x32)
```

Toute autre valeur (par exemple `eMMC 0 (0x2B)` ou `NAND … (0x14)`) : cavaliers à l'envers ou carte posée dans l'autre sens ; voir [[MOCHAbin-Recovery-FR]].

---

## 🔴 Étape 2 — Arrêter le U-Boot d'usine

Vous avez 2 secondes. Appuyez sur **Entrée** (pas Ctrl-C) à `Hit any key to stop autoboot`. Vous obtenez l'invite `=>`.

---

## 🔴 Étape 3 — Charger Tow-Boot en mémoire

Depuis une clé USB en FAT (le U-Boot d'usine n'a pas `scriptaddr` : utiliser `loadaddr`) :

```
usb start
load usb 0:1 $loadaddr Tow-Boot.spi.bin
```

Si vous avez copié vous-même le fichier sur la partition 1 de l'eMMC :

```
mmc dev 0
fatload mmc 0:1 $loadaddr tow-boot/Tow-Boot.spi.bin
```

`$filesize` contient maintenant la taille (la compilation de référence fait 1507632 octets, soit 0x170130).

---

## 🔴 Étape 4 — Écrire et vérifier la SPI

```
sf probe
```

Doit afficher `SF: Detected w25q32 … total 4 MiB`. Si la réponse est `unrecognized JEDEC id bytes: 00, 00, 00`, arrêtez-vous : voir [[MOCHAbin-Recovery-FR]].

```
sf erase 0 0x400000
sf write $loadaddr 0 $filesize
sf read 0x08000000 0 $filesize
cmp.b $loadaddr 0x08000000 $filesize
```

`cmp.b` doit afficher `Total of N byte(s) were the same`. **Seulement alors**, continuez. (`0x08000000` est une adresse de RAM libre, celle que `board/mochabin/boot.cmd` utilise pour le noyau.)

---

## 🔴 Étape 5 — Premier démarrage sur Tow-Boot

```
reset
```

La ligne du BootROM doit toujours être `SPI NOR flash 1 (0x32)`, puis Tow-Boot démarre. Au message `Please press [ESCAPE] or [CTRL+C] to enter the boot menu.` :

- ne faites rien : Tow-Boot démarre l'eMMC SecuBox par `extlinux/extlinux.conf` ;
- ou appuyez sur **ÉCHAP** pour le menu (*Boot from eMMC*, *Firmware Console*, …).

Une fois Linux démarré, poursuivez avec [[First-Boot-Premier-Pas-FR]].

Sur la console, Tow-Boot affiche `mvpp2-N address not set` (pas d'environnement d'usine). Nous n'avons pas vérifié l'effet côté Linux.

---

## 🟢 Sans Tow-Boot — démarrer l'eMMC avec le U-Boot d'usine

Validé le 29/10/2026 sur une MOCHAbin en U-Boot Marvell 2018.03 d'usine, avec une image SecuBox sur l'eMMC. L'environnement d'usine a `loadaddr=0x6000000`, pas de `scriptaddr`, `ramdisk_addr_r=-` et `ethact=mvpp2-0` (la cage SFP+) : ses adresses par défaut finissent en `Synchronous Abort` ou en démarrage sans initrd, et le WAN cuivre est `mvpp2-2`. Arrêtez l'autoboot (**Entrée**), puis :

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

`dhcp` active le WAN cuivre avant Linux (sans lui, la box avait perdu son réseau au banc). Pour le garder à chaque mise sous tension :

```
setenv bootcmd 'setenv ethact mvpp2-2; dhcp; mmc dev 0; fatload mmc 0:1 ${loadaddr} boot.scr; source ${loadaddr}'
saveenv
```

(`kernel_addr_r`, `fdt_addr_r`, `ramdisk_addr_r` et `autoload` doivent avoir été posés avant `saveenv`.) Un script `fix-bootcmd` prêt à l'emploi, qui fait exactement cela, arrive dans le netboot (#3271).

---

## 🟣 Alternative — le script `bubt` (non validé)

L'image doit embarquer `flash-tow-boot.scr` (source : `board/mochabin/flash-tow-boot.cmd`), qui exécute `bubt tow-boot/Tow-Boot.spi.bin spi mmc` puis `reset`, sans étape de vérification. Nous recommandons les étapes manuelles ci-dessus, qui vérifient avant toute coupure.

---

## Voir aussi

- [[MOCHAbin-Recovery-FR]] — récupération par UART, cavaliers, tableau des symptômes
- [[ARM-Installation-FR]] · [[Netboot-Install]] · [[Hardware-Matrix]]

---

*© 2026 CyberMind · Notre-Dame-du-Cruet, Savoie*
