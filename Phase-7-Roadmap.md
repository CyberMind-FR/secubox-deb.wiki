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

## ✅ Phase 7.D — ASGI consolidation (shipped 2026-06-06)

Memory pressure on gk2 came from ~100 per-module uvicorn processes each
carrying its own Python interpreter + FastAPI + Pydantic + Starlette
(~30 MB duplicated × N modules). Phase 7.D collapses that into a single
master uvicorn that mounts every module's FastAPI as a sub-app.

```
nginx /api/v1/<name>/...
  ↓ proxy_pass http://unix:/run/secubox/aggregator.sock:/api/v1/<name>/
secubox-aggregator (1 uvicorn process)
  ├─ /api/v1/ad-guard          → mounted FastAPI (auth/...)
  ├─ /api/v1/admin             → mounted FastAPI
  ├─ /api/v1/auth              → mounted FastAPI
  ├─ ... (119 modules total)
  └─ /health                   → load report (mounted / failed)
```

### What's in the package

- **`secubox-aggregator`** (new deb, ~430 lines) :
  - `aggregator/main.py` — reads `/etc/secubox/aggregator.toml`,
    walks `/usr/lib/secubox/<name>/api/main.py` and mounts each
    FastAPI at `/api/v1/<name>`. Failures isolated per-module via
    try/except, surfaced at `/health`.
  - `systemd/secubox-aggregator.service` — single uvicorn on
    `/run/secubox/aggregator.sock`, `--workers 1 --backlog 400
    --limit-concurrency 200`, `PYTHONOPTIMIZE=1`, `MemoryMax=1G`.
  - `sbin/secubox-aggregator-migrate` — idempotent cutover helper
    (see below).

### Loader strategy (the hard part)

Modules are not pip-installed — they ship as
`/usr/lib/secubox/<name>/api/main.py` so the legacy systemd unit
could `uvicorn api.main:app` from that directory. The aggregator
needs to load 100+ such modules in one interpreter without their
`api/` packages colliding.

The loader builds a **synthetic parent package** per module :

1. `sbx_pkg_<name>` with `__path__ = ["<name>/api"]`
2. Load `api/main.py` as `<pkg>.main` with `__package__ = <pkg>`
3. Relative imports (`from .deps import X`) now resolve through
   `submodule_search_locations` to the right `deps.py`
4. Clear `sys.modules["api"]` and `sys.modules["api.*"]` **before
   and after** every module load so one module's `api.webui_identity`
   cannot shadow another's (the bug that hit `haproxy` after `auth`
   had loaded — both shipped that exact filename)

### Cutover helper

`/usr/sbin/secubox-aggregator-migrate` does the whole flip in one
command :

1. Discover every `/usr/lib/secubox/<name>/api/main.py`
2. Generate `/etc/secubox/aggregator.toml`
3. Restart aggregator, read `/health` to know what mounted
4. Rewrite every nginx `proxy_pass` to target `aggregator.sock` AND
   preserve the `/api/v1/<name>/` prefix upstream — across THREE
   places :
     - `/etc/nginx/secubox.d/*.conf`
     - `/etc/nginx/secubox-routes.d/*.conf`
     - inline `location /api/v1/<name>/` blocks + `/api/` catch-all
       in `sites-enabled/webui.conf`
5. Stop + disable migrated per-module systemd units
6. `nginx -t` + reload, print rollback recipe

Idempotent — re-run after installing any new `secubox-*` package to
fold it into the aggregator.

### Live numbers (gk2, post-reboot)

|                       | Before Phase 7.D    | After Phase 7.D |
|-----------------------|--------------------:|----------------:|
| uvicorn processes     | 103                 | 41              |
| RAM uvicorn (RSS sum) | 3499 MB             | 1984 MB         |
| Free RAM              | 153 MB              | 2.7 GiB (+18×)  |
| Modules mounted       | each on own port    | 119/121 in 1 pr |
| Aggregator RSS        | —                   | ≈170 MB         |

### Gotcha to know if you re-run the migration

The nginx `proxy_pass http://unix:/path/to/sock:/;` syntax with
trailing `:/` strips the matching `location` prefix and sends the
upstream a bare `/foo`. That was fine when each module owned its
own uvicorn at root, but the aggregator mounts every sub-app under
`/api/v1/<name>` — it MUST receive the full prefix. The migration
helper rewrites the `:/` to `:/api/v1/<name>/` so the prefix arrives
intact. If you ever hand-edit a route file, keep that form.

### Two follow-ups (real module bugs, not loader bugs)

- `magicmirror` — `from .routers import mmpm` references a
  `routers/` package that's missing from the deb. Was already
  broken under per-module systemd.
- `openclaw` — `/var/lib/secubox/openclaw/` is `0750 root:root`,
  the aggregator runs as `secubox` and can't traverse it. Fix is
  a postinst chown.

---

## ✅ Phase 7.E — Reboot follow-up sprint (shipped 2026-06-07)

The Phase 7.D reboot exposed a chain of boot-time gaps that broke
the iPhone WireGuard tunnel end-to-end + several detection bugs in
the R3 verification flow. Five packages bumped :

| Package | from → to | Why |
|---|---|---|
| secubox-toolbox | 2.1.0 → **2.2.0** | WG boot survival + R3 detection + NM keyfile |
| secubox-aggregator | 0.1.0 → **0.2.0** | Loader v2 + migration helper v2 |
| secubox-waf | 1.1.3 → **1.2.0** | /bans/history + Tracked Attackers tile |
| secubox-magicmirror | 1.1.0 → **1.1.1** | api/routers/ shipping fix |
| secubox-openclaw | 1.0.0 → **1.0.1** | postinst chown for aggregator user |

### 1. WG boot survival (`secubox-toolbox` 2.2.0)

The `secubox-toolbox-wg-provision` script created its nft table +
peer state at install time only ; reboot wiped everything.

- New `nftables.d/secubox-toolbox-wg.nft` drop-in loaded by
  `nftables.service` : `udp 51820 accept` on inet filter input +
  `inet wg-toolbox` table (postrouting MASQUERADE, forward accept,
  QUIC drop, prerouting DNAT 443/80 → mitm-wg :8081 + DNS DNAT
  10.99.0.1:53 → 10.99.1.1:53 + captive HTTP DNAT
  10.99.0.1:8088 → 10.99.1.1:8088).
- New `secubox-toolbox-wg-restore.service` one-shot
  After=wg-quick@wg-toolbox replays `wg-peers.json` (35 enrolled
  peers) via `wg set`.
- New `unbound/99-secubox-wg.conf` binds unbound on
  `10.99.1.1` + `10.99.0.1` with `ip-transparent`, allows
  `10.99.0.0/16` to query.
- `wg.py` hands out `DNS = 10.99.1.1` on new profiles (was
  `10.99.0.1`, captive-AP IP often linkdown).
- `service.d/20-bind-all.conf` : captive portal uvicorn binds
  `0.0.0.0:8088` so DNAT can route WG peer probes.

### 2. R3 detection chain

The kbin verification card was permanently reading "Hors tunnel R3"
even with the iPhone clearly on the tunnel. Three bugs :

- mitm-wg proxies upstream without preserving the original peer IP →
  toolbox FastAPI sees the box's own WAN IP as the client.
- The detection read `request.client.host` (the upstream proxy peer)
  instead of XFF.
- The JS probe was `<img src="http://10.99.0.1:8088/...">` from an
  HTTPS page : iOS Safari blocks mixed content → request never fires.

**Fix** :

- New `inject_xff.py` mitmproxy addon (loaded first in the launcher)
  attaches `X-Forwarded-For`, `X-R3-Peer: 10.99.1.x`,
  `X-Through-R3-Tunnel: 1` on every upstream request.
- `api.py` new `_client_ip(request)` helper :
  `X-R3-Peer` > leftmost XFF > raw socket peer.
- New `GET /wg/r3-check` returns `{tunnel: bool, peer_ip}` based on
  `_client_ip()`. Same-origin HTTPS so Safari allows it.
- `landing.html.j2` JS rewritten to `fetch('/wg/r3-check')` for
  tunnel detection + `fetch('https://duckduckgo.com/favicon.ico',
  mode: 'no-cors')` for CA-trust verification. The cert probe used
  to target gstatic.com which sits in `ignore_hosts` — so mitm-wg
  passed it through with Google's real cert and the probe never
  actually tested the R3 CA.

### 3. NetworkManager keyfile (Linux import fix)

The wg-quick `.conf` works on iOS / Windows / wg-quick CLI but
Cosmic / GNOME / KDE refuse to bring it up via the GUI :

```
failed to connect to WireGuard VPN: le mot de passe pour
«wireguard.private-key» n'est pas indiqué dans le paramètre
«passwd-file» et nmcli ne peut le demander à l'utilisateur sans
l'option «--ask».
```

Default `private-key-flags=1` (agent-owned) makes nmcli require an
interactive prompt. New endpoint
`GET /wg/profile/new.nmconnection` emits a native NetworkManager
keyfile with `private-key-flags=0` (system-owned). Operator install :

```bash
sudo install -m 0600 village3b-toolbox.nmconnection \
     /etc/NetworkManager/system-connections/
sudo nmcli connection reload
nmcli connection up <conn-id>
```

### 4. Rate-limit on `/api/v1/toolbox/admin/*`

A single Firefox tab on the toolbox admin dashboard accumulated
stacked `setInterval(refreshAll, 10000)` timers across session-
restore + aggregator restarts, ending up hammering the FastAPI at
~530 req/sec.

New nginx drop-in :

```nginx
limit_req_zone $binary_remote_addr zone=sbx_toolbox_admin:10m rate=20r/s;

location ^~ /api/v1/toolbox/admin/ {
    limit_req zone=sbx_toolbox_admin burst=40 nodelay;
    limit_req_status 429;
    proxy_pass http://10.99.0.1:8088/admin/;
    include /etc/nginx/snippets/secubox-proxy.conf;
}
```

Captive-portal `/api/v1/toolbox/` proper stays unlimited so real
users aren't capped. Live impact : load avg 9.16 → 2.34, free RAM
137 MB → 353 MB, aggregator CPU 83 % → 18 %.

### 5. Loader v2 + migration helper v2 (`secubox-aggregator` 0.2.0)

- Loader builds a synthetic parent package `sbx_pkg_<name>` with
  `__path__ → <name>/api`, clears `sys.modules["api*"]` before and
  after each load. 9 of the 11 originally-failing modules now mount
  (relative imports + cross-module `api` shadow both handled).
- Migration helper walks both `/etc/nginx/secubox.d/` AND
  `/etc/nginx/secubox-routes.d/` AND the inline blocks +
  `/api/` catch-all in `sites-enabled/webui.conf`. Preserves
  `/api/v1/<name>/` prefix on every rewrite. Special-cases hub TCP
  `127.0.0.1:8001` → aggregator unix. Skips legacy
  `secubox-*` twin dirs.

### 6. Silenced-but-tracked attackers (`secubox-waf` 1.2.0)

Operator request : drop the attackers at the firewall but keep
visibility on who they are after the CrowdSec decision expires.

- New `GET /bans/history?hours=N&limit=M` aggregates
  `waf-threats.log` per source IP within the window. Returns
  count + first_seen + last_seen + severity_max + top_categories +
  sample_path + `currently_banned` (cross-referenced with the warm
  /bans cache).
- New "Tracked Attackers" glass-card on the WAF dashboard : top 30
  IPs with state badge (🚫 silenced / 👁️ tracked-only), severity,
  top categories, first/last seen.

### Live numbers after the sprint

| | Before | After |
|---|---:|---:|
| Load avg (1 m) | 9.16 | 2.34 |
| Free RAM | 137 MB | 353 MB |
| Aggregator CPU | 83 % | 18 % |
| mitm-wg CPU | 2.1 % | 4.3 % |
| Modules mounted | 117/121 | 117/121 |
| iPhone tunnel | broken | working |
| Banner injection | missing | working |
| R3 verification card | wrong | correct |

### Commits

`8b0d4840` (DNS DNAT + unbound) →
`22748b29` (XFF + bind 0.0.0.0) →
`613de765` (same-origin probe) →
`9ac35005` (cert probe non-whitelisted) →
`7e5c510c` (admin rate-limit) →
`6812dfb0` (NM keyfile).

### Pending follow-ups

- `secubox-ui-manager.service` was looping in `activating(start)`
  consuming 74 % CPU ; masked live, source-side fix not yet shipped.
- `heartbeat` 503 (service-state) and `sentinelle-gsm` 404
  (`/status` instead of `/health`) — minor module-state issues,
  not loader-related.

---

## ✅ Phase 7.E.x — LXC hygiene + auth recovery (shipped 2026-06-08)

Continuation 24 h plus tard. Quatre packages bumped, plus une
découverte architecturale sur la migration mitm-wg en LXC.

| Package | from → to | Why |
|---|---|---|
| secubox-waf | 1.2.0 → **1.2.1** | LXC `mitmproxy.service` `RuntimeMaxSec=21600` + memory caps |
| secubox-toolbox | 2.2.0 → **2.3.2** | auto-detect `/wg/onboard` + NM keyfile name fix + LXC mitm-wg scaffolding |
| secubox-auth | 1.0.1 → **1.0.2** | `ntp_health` fallback chrony → timedatectl |
| secubox-users | 1.4.1 → **1.4.2** | postinst chowns `auth.toml` too |

### 1. LXC mitm WAF hygiene (`secubox-waf` 1.2.1)

Phase 6.P avait shippé `RuntimeMaxSec=21600` pour les host units mais
oublié la LXC. Diagnostic live : `mitmproxy.service` inside `mitmproxy`
LXC tournait 1 d 16 h avec 200 MB RSS, 934 conns persistantes,
**51 % d'eresp** sur le HAProxy backend `mitmproxy_inspector`. Cycle
propre toutes les 6 h ajouté en source.

### 2. Auto-detect `/wg/onboard` (`secubox-toolbox` 2.3.0)

Une URL unique à donner à n'importe qui : sniff `User-Agent` → panneau
de la bonne plate-forme expanded en premier (iOS / Android / Linux /
macOS / Windows). Les autres restent en `<details>` collapsed. Tous
les artefacts (`/wg/profile/new`, `/wg/profile/new.nmconnection`,
`/wg/ca.mobileconfig`, `/wg/ca.pem`, `/wg/qr.png`) restent à leurs
paths existants ; l'onboard compose juste.

### 3. NM connection name fix (`secubox-toolbox` 2.3.1)

Le `.nmconnection` portait `id=Mozilla/5.0 (X11; Linux x86_64;
rv:151.0) Gecko/20100101 Firefox/151.0` (User-Agent brut) dans le
Network panel Cosmic. Switch sur `village3b-r3-<dernier-octet>`.

### 4. LXC mitm-wg scaffolding + finding architectural (`secubox-toolbox` 2.3.2)

Suite de la Phase 7.D : tentative de relocaliser le dernier mitm
host-side dans une LXC.

- `secubox-toolbox-lxc-provision wg` provisionne maintenant la
  LXC `toolbox-mitm-wg` à `10.100.0.62` en **mode privilégié** (drop
  de `lxc.idmap`) — résout la perm denial sur le bind mount
  `/etc/secubox/toolbox/ca-wg` qui bloquait en non-privilégié.
- Launcher `secubox-toolbox-mitm-wg-launch` paramétré par
  `MITM_WG_LISTEN_HOST` (host : `10.99.1.1` / LXC : `0.0.0.0`).

Cutover live tenté + rollback :

- DNAT host re-routé sur `10.100.0.62:8081`, host service disabled.
- Le trafic iPhone atteint la LXC mais chaque flow erre avec
  `Transparent mode failure: FileNotFoundError(2, 'No such file or
  directory')`.
- **Root cause architectural** : `mitmproxy` transparent mode utilise
  `SO_ORIGINAL_DST` pour récupérer le dest IP/port original. Or
  `SO_ORIGINAL_DST` est conntrack-backed, et **conntrack est
  namespace-scoped**. Les entries créées par le `nft prerouting` dans
  le netns hôte sont invisibles depuis le netns de la LXC.

Alternative `mitmproxy --mode wireguard` (la LXC devient elle-même
le wg endpoint, plus de DNAT du tout) explorée — strictement
**single-peer** (le conf généré est un JSON `{server_key, client_key}`,
print exactly un client `[Interface]+[Peer]` block). Migration des 35
peers actuellement enrôlés = ré-onboarding complet OU 35 mitmdump
instances. Pas viable.

**Décision** : mitm-wg reste sur l'hôte. Scaffolding LXC reste
shippée pour une éventuelle archi multi-instance dispatcher dans un
futur Phase 9. Finding documenté inline dans
`toolbox-mitm-wg.conf.template` :

```
KNOWN LIMITATION (Phase 7 #498 cutover attempt 2026-06-08)
Transparent mode in this LXC FAILS when DNAT happens in the host
netns. mitmproxy 11+ uses Linux's SO_ORIGINAL_DST socket option
(conntrack-backed) to recover the original destination IP/port.
conntrack is namespace-scoped — the entries created by the host's
nft prerouting chain are invisible inside the LXC's netns…
```

### 5. Auth recovery (`secubox-auth` 1.0.2 + `secubox-users` 1.4.2)

Symptôme : utilisateur locked out de l'admin UI avec "Clock not synced"
permanent + "Identifiants incorrects" même avec le bon password.
**Trois bugs empilés** que les deux paquets ensemble corrigent :

1. `ntp_health.probe()` appelait uniquement `chronyc` → fallback
   timedatectl ajouté (les SecuBox stock ship `systemd-timesyncd`).
2. Clock à +3.28 s vs NTP, `System clock synchronized: no` malgré
   timesyncd actif. Force-step via `ntpdate` → drift 0.3 ms.
3. **`/etc/secubox/users.json` et `/etc/secubox/auth.toml` étaient
   `root:root`** → l'aggregator user `secubox` ne pouvait lire ni
   l'un ni l'autre → `user_store: fallback to auth.toml... Permission
   denied` → tous les logins → "Identifiants incorrects" quel que
   soit le password.
   - users.json avait été reset par une intervention plus ancienne
     (les `.bak` du 2026-05-16 le confirment).
   - **auth.toml n'avait JAMAIS été chown'd par AUCUN postinst**
     depuis l'install initiale en mai. Dette source originelle.
   - Fix source : `secubox-users` 1.4.2 chowne maintenant les deux à
     `root:secubox 0640`.

Live mitigation également posée : drop-in systemd
`40-etc-secubox-rw.conf` ajoute `/etc/secubox` à `ReadWritePaths`,
nécessaire parce que `verify_totp_for_user` réécrit `last_step` après
chaque verify réussi — sans le RW path, le verify levait 500
`Read-only file system: '/etc/secubox/.users.json.0qt5vaiz'`. Note :
ce paramètre est déjà en source dans `secubox-aggregator` 0.2.1 ;
le drop-in vit jusqu'à ce que le paquet soit upgrade.

### Commits

`c5f0482e` (LXC WAF hygiene + onboard + wg scaffolding) →
`f1418b53` (NM name fix + provisioner refinements) →
`3c4d1cc1` (wg LXC privileged + listen-host env + netns finding) →
`87bd8e51` (ntp_health timedatectl fallback) →
`64e4de16` (postinst chowns auth.toml).

### Pending follow-ups

- Rebuild + dpkg upgrade live sur gk2 pour `secubox-aggregator` 0.2.1
  et `secubox-users` 1.4.2. Tant que pas fait, les mitigations live
  (chown + drop-in) restent en place.
- Investigation : pourquoi `systemd-timesyncd` reste
  `NTPSynchronized: no` sur gk2 même avec NTP servers configurés et
  UDP 123 outbound fonctionnel (`ntpdate` direct marche). Peut-être
  un IPv6-only resolve qui échoue silencieusement.

---

## 🚀 Phase 8 — Anti-tracking opérateur (Utiq) — issue #500 (planning)

**Nouveau tracker ouvert 2026-06-08.** Utiq est le système de tracking
opérateur lancé fin 2023 par le consortium Deutsche Telekom + Orange
+ Telefónica + Vodafone. Identifiant publicitaire au niveau ISP/SIM
qui contourne les défenses navigateur classiques : ce n'est ni un
cookie ni un fingerprint client, mais un identifiant attribué par le
carrier mobile via la SIM.

Le tunnel SecuBox R3 (mitm-wg) **est déjà dans le chemin** : tout le
trafic HTTPS du peer mobile passe par lui, mitmproxy 11 voit les
requêtes vers `*.utiq.com` + le contenu de `utiqLoader.js` en clair.

### Plan — 4 niveaux de défense opt-in par client R3

| Niveau | Action mitm-wg | UX banner |
|---|---|---|
| **R0** | passthrough + log (visibilité) | "Utiq détecté (lecture seule)" |
| **R1** | RST sur `*.utiq.com` + drop loader | "Utiq bloqué" |
| **R2** | 200 OK + corps neutralisé (`mtid=null`) | "Utiq masqué" |
| **R3** | pseudo-mtid forgé via `avatar.py` | "Avatar Utiq actif — tu pollues le pool" |

### Quick Win — 1 j

Addon R0 + R1 seulement, tile banner "🎯 Utiq detecté", tableau brut
`/admin/utiq-events`, schéma SQLite `utiq_events`.

### Phase 2 — 1 sem

R2 (mask `utiqLoader.js` → mtid=null) + R3 (pseudo-avatar publisher-
stable, session-stable, randomisé entre sessions, n'expose jamais
l'IMSI / phone number réel).

### Phase 3 — doctrine + intégration

Section CSPN sur le risque juridique du R3 (forge d'identifiant),
consentement explicite client, banner UX étoffé avec rapport éphémère
24 h, mention dans `/wg/onboard`.

### Références

- Issue tracker : [#500](https://github.com/CyberMind-FR/secubox-deb/issues/500)
- Utiq docs : <https://docs.utiq.com/docs/utiq-technology>
- arXiv academic : <https://arxiv.org/html/2405.09205v1>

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
