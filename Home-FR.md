<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# SecuBox

**CyberMind · Gondwana · Notre-Dame-du-Cruet · Savoie** | [EN](Home) | [中文](Home-ZH)

Solution complète d'appliance de sécurité sous Debian 13 trixie (amd64 et ARM64), en profils de services (minimal, mobile, lite, isp, full…), version courante **v3.0.0-beta.4**. Conçue pour les cartes ARM64 GlobalScale (MOCHAbin, ESPRESSObin, Raspberry Pi) et les systèmes x86_64. **environ 190 paquets** avec plus de **3000 points d'API**.

---

## 🔴 BOOT — Démarrage Rapide

### VirtualBox — une commande, sans cloner ⭐

Nouveautés de la bêta 4 : [[Beta-4]] (banc d'analyse, contact C2 par Tor, registre des botnets).

Testez la bêta 4 dans VirtualBox : le script télécharge l'image de la dernière release, vérifie sa somme SHA256, crée et démarre la VM.

```bash
# Linux, macOS Intel
curl -fsSLO https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-vbox.sh
bash secubox-vbox.sh test
```

```powershell
# Windows
Invoke-WebRequest https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-vbox.ps1 -OutFile secubox-vbox.ps1
powershell -ExecutionPolicy Bypass -File .\secubox-vbox.ps1 test
```

Puis `https://127.0.0.1:9443`, identifiants `admin` / `secubox` (à changer à la première connexion). `install` au lieu de `test` démarre l'installateur. Détails : [[Essayer-dans-VirtualBox]].

### Live USB (Matériel) ⚡

Démarrez directement depuis USB sur du matériel physique :

```bash
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-live-amd64-trixie.img.gz
zcat secubox-live-amd64-trixie.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
```

Voir [[Live-USB-FR]] pour le guide complet.

### Installation APT (Debian existant)

```bash
curl -fsSL https://apt.secubox.in/install.sh | sudo bash
sudo apt install secubox-full   # ou secubox-lite
```

Voir [[Installation-FR]] pour les instructions détaillées.

---

## 🟠 AUTH — Identifiants d'Accès

| Service | Utilisateur | Mot de passe |
|---------|-------------|--------------|
| **Interface Web** | admin | secubox |
| **SSH** | root | secubox |
| **Accès** | https://localhost:9443 | Port SSH 2222 |

---

## 🟢 ROOT — Configuration Requise

| Carte | SoC | Profil | Utilisation |
|-------|-----|--------|-------------|
| MOCHAbin | Armada 7040 | Full | Passerelle Entreprise |
| ESPRESSObin v7 2 Go (sans eMMC) | Armada 3720 | Lite | Routeur Maison/PME |
| ESPRESSObin Ultra | Armada 3720 | Lite+ | Maison avec Wi-Fi |
| Raspberry Pi 4 / 400 | BCM2711 | Minimal, Mobile, Lite | Kiosque, nœud du maillage |
| Raspberry Pi 400 | BCM2711 | Full | Projets Maker |
| VM x86_64 | Tous | Full | Test/Développement |
| QEMU ARM64 | Émulé | Full | Test ARM sur x86 |

---

## 🟣 MIND — Aperçu des Fonctionnalités

| Stack | Description | Modules |
|-------|-------------|---------|
| 🟠 **AUTH** | Authentification, ZeroTrust, MFA | auth, portal, users, nac |
| 🟡 **WALL** | Pare-feu, WAF, IDS/IPS, veille d'authentification | waf, authwatch, threats, ipblock |
| 🔴 **BOOT** | Déploiement, provisioning | cloner, vault, vm |
| 🟢 **ROOT** | Système, CLI, durcissement | core, hub, system, console |
| 🔵 **MESH** | Réseau, WireGuard, QoS | wireguard, haproxy, netmodes, turn |

**Total : environ 190 paquets**

Voir [[Modules|MODULES-FR]] pour la documentation complète des modules.

---

## 🔵 MESH — Documentation

### Pour Commencer
- [[Démarrage rapide VirtualBox|Live-USB-VirtualBox]] ⭐
- [[Live-USB-FR]] — Guide USB bootable
- [[ARM-Installation-FR]] — Cartes ARM & U-Boot ⚡
- [[QEMU-ARM64]] — Émulation ARM sur x86 🖥️

### Configuration
- [[Configuration-FR]] — Configuration système
- [[Troubleshooting-FR]] — Problèmes courants

### Référence
- [[Modules|MODULES-FR]] — Les 128 modules
- [[API-Reference-FR]] — API REST (2000+ endpoints)

---

## 🟡 WALL — Fonctionnalités de Sécurité

- **sbxwaf** — WAF souverain : motif détecté → bannissement noyau nftables
- **sbx-authwatch** — SSH/SMTP/IMAP et leurres, vers le même ensemble de bannissement
- **WAF** — 300+ règles ModSecurity
- **nftables** — Politique DROP par défaut
- **AI-Insights** — Détection ML des menaces
- **IPBlock** — Gestion automatique des blocklists
- **MAC-Guard** — Contrôle des adresses MAC

---

## Liens

- [Dépôt GitHub](https://github.com/CyberMind-FR/secubox-deb)
- [Releases](https://github.com/CyberMind-FR/secubox-deb/releases)
- [Issues](https://github.com/CyberMind-FR/secubox-deb/issues)
- [CyberMind](https://cybermind.fr)

---

## Licence

**CMSD-1.0** (CyberMind Source-Disclosed License) — Code source lisible, droits réservés.

| ✅ Autorisé | ❌ Interdit |
|------------|------------|
| Lire et étudier le code | Utiliser en production |
| Compiler pour test/audit | Redistribuer ou créer des dérivés |
| Publier résultats de recherche sécurité | Intégrer dans d'autres produits |
| Citer en contexte académique/journalistique | Proposer en SaaS |

**ANSSI CSPN Ready** : Audits par laboratoires accrédités (CESTI, CC) autorisés sans autorisation préalable.

Voir [LICENCE-CMSD-1.0.md](https://github.com/CyberMind-FR/secubox-deb/blob/master/LICENCE-CMSD-1.0.md) (FR, référence) ou [LICENSE-CMSD-1.0.en.md](https://github.com/CyberMind-FR/secubox-deb/blob/master/LICENSE-CMSD-1.0.en.md) (EN).

---

*© 2024-2026 [CyberMind](https://cybermind.fr) · Gérald Kerma · Notre-Dame-du-Cruet, Savoie*
