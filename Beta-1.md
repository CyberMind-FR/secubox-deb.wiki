<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# SecuBox bêta 1

🔴 **BOOT** — déploiement et mise en service

**À quoi ça sert.** Démarrer SecuBox depuis une clé USB ou une carte, sur un réseau existant, pour bloquer publicités, adwares et traqueurs sans mode routeur. Le chiffrement du disque arrivera avec la bêta 2.

Téléchargement : [release v3.0.0-beta.1](https://github.com/CyberMind-FR/secubox-deb/releases/tag/v3.0.0-beta.1).

## Choisir son matériel

| Matériel | Image mobile | Écran | Mémoire conseillée | État |
|---|---|---|---|---|
| PC amd64 | `secubox-live-amd64-trixie.img.gz` | kiosque | 4 Go (2 Go passent, avec swap) | essayée en machine virtuelle |
| Raspberry Pi 4/400 | `secubox-mobile-rpi-arm64-trixie.img.gz` | kiosque HDMI | 4 Go | pas encore démarrée |
| Raspberry Pi 4 + écran 7" | `secubox-mobile-rpi4-dsi-arm64-trixie.img.gz` | kiosque tactile | 4 Go | pas encore démarrée |
| MOCHAbin | `secubox-mochabin-live-usb.img.gz` | aucun, webui par le réseau | mémoire de la carte | pas encore démarrée |
| ESPRESSObin v7 | pas d'image mobile dans cette bêta : `minimal` sur disque | aucun, webui par le réseau | 1 à 2 Go | prévue après la bêta 1 |

Les mémoires conseillées sont des estimations, sauf pour le PC amd64, mesuré en machine virtuelle. Elles seront confirmées sur le matériel.

**Sans kiosque, la webui reste complète.** Ouvrez `https://<adresse-de-la-box>/` depuis un téléphone ou un PC du réseau. L'adresse figure dans la liste des appareils de votre box Internet.

## Mesures de référence

Clé mobile amd64 en machine virtuelle, avec kiosque et 2 Go de mémoire :

| Mesure | Résultat |
|---|---|
| Démarrage complet | 54 s (noyau 18 s, système 36 s) |
| Services actifs | 46, dont 24 SecuBox |
| Mémoire utilisée | 1 231 Mo sur 1 954, plus 738 Mo de swap |
| Chromium (kiosque) | environ 950 Mo, somme surestimée par la mémoire partagée |
| Écriture sur la persistance | 210 Mo |

Le même système, sans redémarrer, avec le kiosque puis sans :

| Mesure | Avec kiosque | Sans kiosque |
|---|---|---|
| Mémoire et swap utilisés | environ 1 720 à 2 050 Mo | environ 1 450 à 1 760 Mo |
| Charge processeur (1 min) | 1,4 à 1,7 | 0,1 à 0,2 |
| Services actifs | 46 | 43 |

Retirer le kiosque libère donc environ 270 à 290 Mo et surtout le processeur. Le temps de démarrage sans kiosque et la comparaison avec `lite` restent à mesurer.

## Autres images

Chaque carte (MOCHAbin, VM x64 et arm64, Raspberry Pi 4/400, ESPRESSObin v7 et Ultra) existe aussi en image disque `lite` et `minimal`. Les profils `isp` et `full` n'ont pas d'image : ils s'installent au premier démarrage depuis le dépôt apt.

## Limites de cette bêta

- **Pas encore essayé :** Freebox réelle, IPv6, vraie clé USB sur un autre PC, TV Privacy sur un vrai téléviseur, installation d'un profil au premier démarrage.
- **Clé en Wi-Fi ou derrière un répéteur :** la clé ne règle pas la Freebox et le signale. Branchez-la en filaire.
- **Clé arrachée sans extinction :** le DNS de la box reste réglé sur la clé. Remettez-le à la main dans l'interface de la box.
- **Tableau de bord :** les pages Dashboard, Vue d'ensemble et Santé peuvent afficher des états différents, et le mode réseau, l'espace disque et la barre d'état sont inexacts ou mal placés. Le blocage n'est pas concerné.
- **Mot de passe :** changez le mot de passe par défaut dès la première connexion.
