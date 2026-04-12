# SecuBox Roadmap

[Français](Roadmap-FR) | [中文](Roadmap-ZH)

Current version: **v1.6.5** (April 2026)

## v1.7.0 — Q2 2026

### Networking
- [ ] **Bridge Mode Improvements** — Transparent inline mode with DPI
- [ ] **VLAN Support** — Tagged VLAN management in netmodes
- [ ] **IPv6 Full Support** — Dual-stack for all services

### Security
- [ ] **CrowdSec v2** — Updated scenarios and parsers
- [ ] **ANSSI CSPN Prep** — Audit logging and compliance reports
- [ ] **ZKP Auth v2** — Performance improvements

### UI/UX
- [ ] **Mobile Dashboard** — Responsive design optimization
- [ ] **Dark/Light Theme** — User preference toggle
- [ ] **Real-time Alerts** — WebSocket notifications

## v1.8.0 — Q3 2026

### SOC Features
- [ ] **Fleet Management** — Multi-device orchestration
- [ ] **Alert Correlation** — Cross-device event analysis
- [ ] **Threat Maps** — Geographic visualization

### Applications
- [ ] **Nextcloud v30** — Latest upstream
- [ ] **Matrix v2** — Federation improvements
- [ ] **AI Gateway v2** — Multiple LLM backends

### Hardware
- [ ] **Raspberry Pi 5** — Full support
- [ ] **Orange Pi 5** — RK3588 support
- [ ] **x86 Mini PCs** — Intel N100 optimization

## v2.0.0 — Q4 2026

### Major Features
- [ ] **MirrorNet** — P2P mesh networking
- [ ] **Chain of Hamiltonians** — Distributed trust
- [ ] **HamCoin Integration** — Proof-of-security rewards

### Enterprise
- [ ] **Multi-tenant Mode** — Isolated customer environments
- [ ] **API Gateway** — Rate limiting, authentication
- [ ] **Audit Dashboard** — CSPN compliance reporting

---

## Completed

### v1.6.5 (April 2026)
- [x] Kiosk GUI mode (default boot)
- [x] Plymouth animated splash
- [x] X11 input device fix
- [x] Bridge mode boot option
- [x] Console TUI option

### v1.6.0 (March 2026)
- [x] 124 packages milestone
- [x] Live USB hybrid boot (UEFI + BIOS)
- [x] Persistence partition
- [x] VirtualBox 2-minute setup

### v1.5.x (Feb 2026)
- [x] ESPRESSObin v7 support
- [x] Raspberry Pi 400 support
- [x] ARM64 cross-compilation

---

## Hardware Support Matrix

| Board | Status | Profile | Notes |
|-------|--------|---------|-------|
| **MOCHAbin** | ✅ Full | Full | Primary target |
| **ESPRESSObin v7** | ✅ Full | Lite | 1GB RAM limit |
| **ESPRESSObin Ultra** | ✅ Full | Lite+ | WiFi included |
| **Raspberry Pi 4/5** | ✅ Full | Full | 4GB+ recommended |
| **Raspberry Pi 400** | ✅ Full | Full | Keyboard included |
| **x86_64 VM** | ✅ Full | Full | VirtualBox, QEMU |
| **x86_64 Hardware** | ✅ Full | Full | Intel/AMD |
| **Orange Pi 5** | 🔄 WIP | Full | Q3 2026 |
| **Banana Pi R4** | 📋 Planned | Full | Q4 2026 |

---

## Feature Requests

Submit feature requests via [GitHub Issues](https://github.com/CyberMind-FR/secubox-deb/issues/new?template=feature_request.md).

## Contributing

See [CONTRIBUTING.md](https://github.com/CyberMind-FR/secubox-deb/blob/master/CONTRIBUTING.md) for guidelines.
