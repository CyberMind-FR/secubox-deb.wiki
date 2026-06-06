# Phase 7 — Roadmap WAF active enforcement

*Last updated 2026-06-06*

This page tracks the full Phase 7 plan : what shipped, what's running live,
and what remains. Each sub-phase is shippable independently — order
optimized for value-per-effort.

---

## ✅ Phase 7.A — Bridge mitm WAF → CrowdSec (shipped)

Closes the loop : pattern detection → kernel drop.

```
mitm WAF (LXC)
  │ pattern match : count ≥ BAN_THRESHOLD (3 in 5 min)
  │   ↓
  │ POST /v1/alerts (JWT watcher auth) via socat 10.100.0.1:8080
  │   ↓
  │ CrowdSec LAPI → decision
  │   ↓
  │ crowdsec-firewall-bouncer → nft drop, table ip crowdsec
  │
  └─ Subsequent packets DROPPED at netdev/input (kernel-level)
```

Round-trip end-to-end : ~12 seconds. Full details on
[WAF-active-enforcement](WAF-active-enforcement) page.

---

## ✅ Phase 7.A.2 — Automation + dashboard (shipped)

- Backport secubox-waf : Phase 6.J Connection:close + Phase 7.A bridge
- `debian/postinst` auto-runs `secubox-waf-cs-bridge-setup` on install
- API endpoint `GET /api/v1/mitmproxy/waf/enforcement` (JWT-gated)
- Web page `/mitmproxy/threats.html` : 6 KPI cards + 2 tables,
  auto-refresh 5s

---

## ✅ Phase 7.B — Pre-mitm enforcement (shipped)

- **nft rate-limit** : `inet secubox_waf_ratelimit` table.
  `tcp flags syn tcp dport {80,443} limit rate over 30/second burst 50 packets`
  → adds to `@offenders_v4` with 5-min self-healing TTL → drop.
  Catches slowloris/SYN-flood that CrowdSec's `http-probing` scenario
  doesn't see (no parseable nginx log).
- **Honeypot routes** : nginx returns 200 + custom log on `/wp-admin`,
  `/.env`, `/.git/config`, `/phpmyadmin`, `/actuator`,
  `/autodiscover`, etc. WAF counts repeat probes → CrowdSec via Phase
  7.A bridge.

---

## ✅ Phase 6.N — Dynamic whitelist learning (shipped, related to 7.B)

mitm-wg auto-learns cert-pinned hosts to prevent retry storms.

Threshold-based : if a SNI causes 3 handshake failures within 5 min, the
`cert_pin_detect` addon appends a normalized regex pattern to
`/var/lib/secubox/toolbox/mitm-bypass-dynamic.conf`. A systemd `.path`
watcher restarts mitm-wg after 10s of dust-settling. The launcher merges
static + dynamic bypass lists into a single `ignore_hosts` regex.

Result : tunnel perf no longer collapses when Chrome/Android apps spam
new cert-pinned subdomains (Google Play People-PA, Apple Push, etc.).

---

## ✅ Phase 6.O — Kernel + memory + network perf tuning (shipped)

Sysctl + THP tuning live on gk2 :

- `vm.swappiness = 10` (was 60)
- `vm.vfs_cache_pressure = 50`
- `vm.dirty_background_ratio = 5`, `vm.dirty_ratio = 15`
- `net.core.{rmem,wmem}_max = 16 MiB` (was 200 KiB)
- `net.core.netdev_max_backlog = 8000` (8× default)
- `net.ipv4.tcp_fastopen = 3`
- `net.ipv4.tcp_max_syn_backlog = 4096`
- `net.ipv4.tcp_tw_reuse = 1`
- THP : `always` → `madvise`

Live effect : load avg 8.08 → 4.75 in 5 min. ESTAB 942 → 81.

BBR + fq qdisc skipped (not compiled in this Marvell kernel — would need
kernel rebuild with `CONFIG_TCP_CONG_BBR` + `CONFIG_NET_SCH_FQ`).

---

## 🟡 Phase 7.C — Remaining (long-term)

Three independent tracks. Decisions from 2026-06-06 :

| # | Sub-phase | Decision | Notes |
|---|-----------|----------|-------|
| 1 | Cohabitation Python WAF + ModSec | YES, **dynamique** | Both run, ModSec at HAProxy frontend, mitm WAF kept for SecuBox-specific patterns + bridge |
| 2 | eBPF/XDP for blacklist drop | YES | Driver constraints noted (Marvell DSA = generic XDP only — ~2-3× gain not 200×) |
| 3 | CrowdSec Hub federation | YES — **pas grave** sur anonymisation | Push our bans + pull collective blocklist |
| 4 | This wiki page | YES | You're reading it |

### 7.C.1 — eBPF/XDP kernel filter

**Goal** : drop known-bad source IPs in the kernel before HAProxy sees them.

**Current** : crowdsec-firewall-bouncer (nftables mode) inserts into
`set crowdsec-blacklists`. nft matches at `input` hook priority -200.
Cost per dropped packet ≈ 10 µs.

**Target** : same drop, but via `BPF_MAP_TYPE_HASH` in XDP. Cost ≈ 50 ns.
200× faster in **theory**. In practice on Marvell DSA (`lan0` driver) only
`XDP_GENERIC` is available (post-stack hook), giving ~2-3× gain.

**Effort** : 1-2 weeks (apt install crowdsec-firewall-bouncer-bpf if it
appears in repos, or build manually ; config ; XDP attach to wan0 ;
benchmark).

**Status** : not started. Hardware-limited gain may not justify the
complexity on this board ; revisit when porting to AMD64 / boards with
real NIC drivers.

### 7.C.2 — ModSecurity + Python WAF cohabitation dynamique

**Goal** : add OWASP Core Rule Set coverage (1000+ rules, well-maintained,
catches OWASP Top 10) without losing SecuBox-specific logic.

**Design (cohabitation dynamique)** :

```
HTTP request
  ↓
HAProxy frontend
  ├─ first pass : modsec_filter (CRS rules) via libmodsecurity3 / SPOA
  │     ↓
  │     anomaly score < threshold → pass to next stage
  │     anomaly score ≥ threshold → 403 + log to CrowdSec
  │
  └─ second pass : backend mitmproxy (SecuBox custom rules + cookie audit
                   + Phase 6.N dynamic whitelist + Phase 7.A bridge)
```

**Why dynamique** : both WAFs can ban via the Phase 7.A bridge. A request
might pass ModSec but trip mitm's SecuBox-specific patterns (e.g. a
vhost-specific path probe). The composed decision is whichever fires
first.

**Effort** : 2-3 weeks. Hardest is HAProxy compile-with-modsec or SPOA
sidecar packaging.

**Status** : not started. Highest expected value of the 3.

### 7.C.3 — Federation threat intel

**Goal** : benefit from collective knowledge.

**Pull** :

- CrowdSec Hub (community blocklist) — `cscli console enroll` (free)
- AlienVault OTX daily pulse subscriptions — API key
- Spamhaus DROP / EDROP — daily cron + nft set update
- Tor exit list — policy-dependent (tag or drop)

**Push** :

- Our `origin=secubox-waf` decisions can be opted-in to CrowdSec Hub
  community contribution.
- Optionally also AbuseIPDB with category tagging.

**Effort** : ~1 week (mostly config + 1 small cron script per source).

**Status** : not started. Quick win, low risk — recommended first.

---

## Order of execution (recommendation)

1. **7.C.3 federation** — fastest value, lowest risk. Adds 50k+ known-bad
   IPs to the blocklist at zero effort once enrolled.
2. **7.C.2 ModSec cohabitation** — real WAF coverage of OWASP Top 10.
   Highest defensive value. Needs careful regression testing of existing
   vhosts.
3. **7.C.1 eBPF** — last because the hardware-limited gain on Marvell DSA
   may not justify the work. Revisit when porting to better NICs.

---

## See also

- [WAF-active-enforcement](WAF-active-enforcement) — Phase 7.A/A.2/B detail
- [FAQ-Troubleshooting](FAQ-Troubleshooting) — operator runbook
- [R3-WireGuard-install](R3-WireGuard-install) — portable tunnel install
- GitHub issue [#498](https://github.com/CyberMind-FR/secubox-deb/issues/498)
  — public Phase 7 tracker

🌐 SecuBox-Deb · CyberMind / Gérald Kerma · [cybermind.fr](https://cybermind.fr)
