<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# SecuBox

**CyberMind · Gondwana · Notre-Dame-du-Cruet · Savoie** | [EN](Home) | [FR](Home-FR) | [中文](Home-ZH)

Vollständige Sicherheitsappliance-Lösung auf Debian 13 trixie (amd64 und ARM64) mit Dienstprofilen (minimal, mobile, lite, isp, full…), aktuelle Version **v3.0.0-beta.2**. Entwickelt für GlobalScale ARM64-Boards (MOCHAbin, ESPRESSObin, Raspberry Pi) und x86_64-Systeme. **rund 190 Pakete** mit **2000+ API-Endpunkten**.

---

## 🔴 BOOT — Schnellstart

### VirtualBox — ein Befehl, ohne Klonen ⭐

Beta 2 in VirtualBox testen: das Skript lädt das Image der neuesten Release, prüft die SHA256-Summe, erstellt und startet die VM.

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

Dann `https://127.0.0.1:9443`, Zugang `admin` / `secubox` (beim ersten Login ändern). `install` statt `test` startet den Installer. Details: [[Essayer-dans-VirtualBox]].

### Live USB (Hardware) ⚡

Direkt von USB auf physischer Hardware booten:

```bash
wget https://github.com/CyberMind-FR/secubox-deb/releases/latest/download/secubox-live-amd64-trixie.img.gz
zcat secubox-live-amd64-trixie.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
```

Siehe [[Live-USB]] für vollständige Anleitung.

### APT-Installation (Bestehendes Debian)

```bash
curl -fsSL https://apt.secubox.in/install.sh | sudo bash
sudo apt install secubox-full   # oder secubox-lite
```

Siehe [[Installation]] für detaillierte Anweisungen.

---

## 🟠 AUTH — Zugangsdaten

| Dienst | Benutzername | Passwort |
|--------|--------------|----------|
| **Web UI** | admin | secubox |
| **SSH** | root | secubox |
| **Zugang** | https://localhost:9443 | SSH Port 2222 |

---

## 🟢 ROOT — Systemanforderungen

| Board | SoC | Profil | Anwendungsfall |
|-------|-----|--------|----------------|
| MOCHAbin | Armada 7040 | Full | Enterprise Gateway |
| ESPRESSObin v7 2 GB (ohne eMMC) | Armada 3720 | Lite | Home/SMB Router |
| ESPRESSObin Ultra | Armada 3720 | Lite+ | Home mit Wi-Fi |
| Raspberry Pi 4 / 400 | BCM2711 | Minimal, Mobile, Lite | Kiosk, Mesh-Knoten |
| Raspberry Pi 400 | BCM2711 | Full | Maker-Projekte |
| VM x86_64 | Beliebig | Full | Test/Entwicklung |
| QEMU ARM64 | Emuliert | Full | ARM-Tests auf x86 |

---

## 🟣 MIND — Funktionsübersicht

| Stack | Beschreibung | Module |
|-------|--------------|--------|
| 🟠 **AUTH** | Authentifizierung, ZeroTrust, MFA | auth, portal, users, nac |
| 🔴 **BOOT** | Deployment, Bereitstellung | cloner, vault, vm |
| 🟢 **ROOT** | System, CLI, Härtung | core, hub, system, console |
| 🔵 **MESH** | Netzwerk, WireGuard, QoS | wireguard, haproxy, netmodes, turn |

**Gesamt: rund 190 Pakete**

Siehe [[Module|MODULES-DE]] für vollständige Moduldokumentation.

---

## 🔵 MESH — Dokumentation

### Erste Schritte
- [[VirtualBox Schnellstart|Live-USB-VirtualBox]] ⭐
- [[Live-USB]] — Bootfähiges USB-Handbuch
- [[ARM-Installation]] — ARM-Boards & U-Boot ⚡
- [[QEMU-ARM64]] — ARM-Emulation auf x86 🖥️

### Konfiguration
- [[Configuration]] — Systemkonfiguration
- [[Troubleshooting]] — Häufige Probleme

### Referenz
- [[Module|MODULES-DE]] — Alle Module
- [[API-Reference]] — REST API (2000+ Endpunkte)

---

## 🟡 WALL — Sicherheitsfunktionen

- **WAF** — 300+ ModSecurity-Regeln
- **nftables** — Standard-DROP-Richtlinie
- **AI-Insights** — ML-Bedrohungserkennung
- **IPBlock** — Automatisierte Blocklist-Verwaltung
- **MAC-Guard** — MAC-Adresskontrolle

---

## Links

- [GitHub Repository](https://github.com/CyberMind-FR/secubox-deb)
- [Releases](https://github.com/CyberMind-FR/secubox-deb/releases)
- [Issues](https://github.com/CyberMind-FR/secubox-deb/issues)
- [CyberMind](https://cybermind.fr)

---

## Lizenz

**CMSD-1.0** (CyberMind Source-Disclosed License) — Quellcode einsehbar, Rechte vorbehalten.

| ✅ Erlaubt | ❌ Verboten |
|-----------|------------|
| Code lesen und studieren | Produktionseinsatz |
| Kompilieren für Tests/Audits | Weiterverteilung oder Ableitungen |
| Sicherheitsforschung veröffentlichen | Integration in andere Produkte |
| Akademische/journalistische Zitate | Als SaaS anbieten |

**ANSSI CSPN Ready**: Audits durch akkreditierte Labore (CESTI, CC-Äquivalente) ohne vorherige Genehmigung erlaubt.

Siehe [LICENCE-CMSD-1.0.md](https://github.com/CyberMind-FR/secubox-deb/blob/master/LICENCE-CMSD-1.0.md) (FR, maßgeblich) oder [LICENSE-CMSD-1.0.en.md](https://github.com/CyberMind-FR/secubox-deb/blob/master/LICENSE-CMSD-1.0.en.md) (EN).

---

*© 2024-2026 [CyberMind](https://cybermind.fr) · Gérald Kerma · Notre-Dame-du-Cruet, Savoie*
