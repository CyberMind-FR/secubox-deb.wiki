<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# Récupération d'une MOCHAbin

[EN](MOCHAbin-Recovery) | **[FR](MOCHAbin-Recovery-FR)** | **v3.0.0-alpha.12**

⚡ Remettre en marche une MOCHAbin (GlobalScale, Marvell Armada 7040) qui ne démarre plus : récupération par UART, menu Tow-Boot, réécriture de la SPI. Validé sur une vraie carte le 2026-10-29. Première installation : [[MOCHAbin-Tow-Boot-Install-FR]].

---

## 🔴 Ce qu'il faut

- Le câble console micro-USB (série, **115200 8N1**), par exemple `screen /dev/ttyUSB0 115200`.
- `Tow-Boot.spi.bin` (compilation : `board/mochabin/README.md`, résultat dans `tools/Tow-Boot/output/`).
- Sur le PC : l'outil `mvebu64boot` (licence GPLv3).
- Une clé USB en FAT contenant `Tow-Boot.spi.bin` (pour réécrire la SPI).

> 🔒 Ne jamais couper l'alimentation pendant un transfert ou une écriture.

---

## 🔴 Étape 1 — Cavaliers de démarrage (J17 à J22)

R = broches 1-2, L = broches 2-3.

| Source de démarrage | Code BootROM | J17 | J18 | J19 | J20 | J21 | J22 |
|---------------------|--------------|-----|-----|-----|-----|-----|-----|
| SPI NOR | 0x32 | L | R | L | L | R | R |
| eMMC | 0x2B | R | R | L | R | L | R |

Depuis une position eMMC bien lue, passer en SPI revient à basculer **J17, J20 et J21**.

**Vérifiez toujours la ligne du BootROM sur la console série**, quelle que soit l'apparence des cavaliers :

| Ligne | Signification |
|-------|---------------|
| `Booting from SPI NOR flash 1 (0x32)` | SPI |
| `Booting from eMMC 0 (0x2B)` | eMMC |
| `Booting from NFC NAND flash 0 (0x14)` | Position NAND. Il n'y a pas de NAND sur la carte : le BootROM échoue quatre fois puis affiche `Trying Uart..`. C'est la position la plus fiable pour une récupération par UART, car elle ne touche ni la SPI ni l'eMMC. |

Pièges :

- Une carte posée dans l'autre sens fait lire **tous** les cavaliers à l'envers.
- Si la valeur lue est l'inverse bit à bit de celle voulue (0x14 au lieu de 0x2B), tous les cavaliers sont à l'envers.

---

## 🔴 Étape 2 — Récupération par UART

1. Placez la carte dans une position qui finit sur `Trying Uart..` (position NAND, ou SPI/eMMC illisible après quatre échecs).
2. Sur le PC, **avant la mise sous tension** (l'outil utilise le port série : fermez votre terminal) :

```bash
mvebu64boot -b Tow-Boot.spi.bin /dev/ttyUSB0
```

3. Mettez la carte sous tension. Le BootROM affiche `Trying Uart..` et le transfert commence : un préambule de 385 Ko, puis le chargeur de 1,1 Mo. Compter environ **3 minutes**. **Ne coupez pas l'alimentation.**
4. Sur certaines cartes, le transfert casse en route (`BootROM rejected it` / `did not respond`). Relancez la commande : le BootROM revient seul en attente UART.
5. Tow-Boot tourne alors **en mémoire** seulement. Rien n'est encore écrit.

---

## 🔴 Étape 3 — Menu Tow-Boot et console du micrologiciel

Au message `Please press [ESCAPE] or [CTRL+C] to enter the boot menu.`, appuyez sur **ÉCHAP**. Ctrl-C n'a pas arrêté le démarrage automatique.

Entrées du menu : Boot from SD, Boot from eMMC, Boot from USB, Boot from (scsi0), Boot from PXE, Boot from DHCP, Rescan USB, **Firmware Console**, Reboot, Shutdown.

*Firmware Console* donne l'invite `=>`. `run menucmd` revient au menu.

---

## 🔴 Étape 4 — Réécrire la SPI depuis `=>`

```
sf probe
```

Doit afficher `SF: Detected w25q32 … total 4 MiB`. Sinon, voir le tableau plus bas.

Chargez l'image en mémoire depuis la clé USB :

```
usb start
load usb 0:1 $loadaddr Tow-Boot.spi.bin
```

(Ou depuis la partition 1 de l'eMMC avec `fatload mmc 0:1 $loadaddr tow-boot/Tow-Boot.spi.bin` si vous l'y avez copié (il n'est pas livré dans l'image), voir `board/mochabin/flash-tow-boot.cmd`.)

Effacez, écrivez, puis **vérifiez** :

```
sf erase 0 0x400000
sf write $loadaddr 0 $filesize
sf read 0x08000000 0 $filesize
cmp.b $loadaddr 0x08000000 $filesize
```

`cmp.b` doit afficher `Total of N byte(s) were the same`. **Seulement alors**, coupez. Remettez les cavaliers en SPI (0x32), contrôlez la ligne du BootROM, et démarrez.

---

## 🟣 Variante — eMMC boot0 (à essayer, non garantie)

Depuis `=>`, avec `Tow-Boot.mmcboot.bin` sur la clé USB (forme reprise de `board/mochabin/README.md`) :

```
usb start
load usb 0:1 $loadaddr Tow-Boot.mmcboot.bin
mmc dev 0 1
mmc write $loadaddr 0 0xb80
mmc bootbus 0 1 0 0
mmc partconf 0 1 1 0
```

Relisez avec `mmc read` et comparez avec `cmp.b` avant de redémarrer, puis utilisez la position eMMC des cavaliers (0x2B). **Certaines cartes ont un BootROM qui ne sait pas lire l'eMMC** (`EMMC - Error interrupt: 00018000`, `Failed 00000061`, `failed reading from boot position`) : ce n'est pas une solution de secours garantie. Préférez la SPI.

---

## 🟢 Symptôme → cause → que faire

| Symptôme | Cause | Que faire |
|----------|-------|-----------|
| Rien sur la console | Mauvais port, câble ou vitesse | Console micro-USB, 115200 8N1 |
| `Booting from NFC NAND flash 0 (0x14)`, quatre échecs, `Trying Uart..` | Position NAND (pas de NAND sur la carte), ou tous les cavaliers à l'envers si vous visiez l'eMMC | Récupération UART (étape 2) ; pour démarrer en SPI/eMMC, corriger les cavaliers |
| Code lu = inverse de celui voulu | Cavaliers à l'envers, ou carte posée dans l'autre sens | Inverser tous les cavaliers ; vérifier la ligne BootROM |
| `Booting from SPI NOR flash 1 (0x32)` puis `Error: Recieved exception number 4` et `Failed boot attempt` | Contenu de la SPI illisible | Récupération UART, puis réécriture de la SPI (étape 4) |
| `EMMC - Error interrupt: 00018000`, `Failed 00000061`, `failed reading from boot position` | Le BootROM de cette carte ne sait pas lire l'eMMC | Démarrer en SPI, ou par UART |
| `mvebu64boot` : `BootROM rejected it` / `did not respond` | Transfert cassé en route | Relancer la commande ; le BootROM revient en attente UART |
| `sf probe` : `unrecognized JEDEC id bytes: 00, 00, 00` | Puce SPI défaillante ou intermittente. Sur la carte de test, elle ne répondait qu'après une vraie coupure de 10 s et redevenait muette après une lecture ratée | Remplacer la W25Q32 (SOIC-8, toute SPI NOR de 4 Mio ou plus) ; en attendant, UART à chaque fois |
| `cmp.b` signale une différence | Mauvaise écriture ou puce peu fiable | Ne pas couper ; effacer et réécrire, revérifier `sf probe` |
| Ctrl-C n'arrête pas le démarrage | Ignoré par Tow-Boot ici | Appuyer sur ÉCHAP |
| Le U-Boot d'usine part en TFTP (netboot) au lieu de l'eMMC | Commande de démarrage par défaut d'usine | Installer Tow-Boot dans la SPI ([[MOCHAbin-Tow-Boot-Install-FR]]) |
| `scriptaddr` inconnue dans le U-Boot d'usine | La variable n'y existe pas | Utiliser `loadaddr` |
| `mvpp2-N address not set` sur la console | Tow-Boot sans environnement d'usine | Informatif ; l'effet côté Linux n'a pas été vérifié |

---

## Voir aussi

- [[MOCHAbin-Tow-Boot-Install-FR]] — première installation avec Tow-Boot
- [[ARM-Installation-FR]] — installation ARM générale
- [[Netboot-Install]] — netboot de la MOCHAbin

---

*© 2026 CyberMind · Notre-Dame-du-Cruet, Savoie*
