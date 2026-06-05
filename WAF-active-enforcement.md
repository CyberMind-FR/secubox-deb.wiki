# WAF Active Enforcement (Phase 7)

*Active dropping of attacker IPs at kernel level. Shipped 2026-06-05.*

This page documents the 3-tier enforcement pipeline that turns WAF
detections into actual `nft` drops within seconds.

---

## Why

Before Phase 7 the SecuBox mitm WAF would :

* match request patterns (SQLi, XSS, LFI, RCE, scanner signatures)
* return a warning page to the client
* log the threat to `/data/mitmproxy/data/threats.log`
* increment in-memory `threat_counts[ip]`
* **but never drop the offender at the network layer**

Result : the same scanner kept hammering port 443. Every probe cost a TLS
handshake + regex run + log write. Over hours, the `threat_counts` dict
grew to thousands of entries, and 800+ upstream sockets accumulated in
mitm's keep-alive pool (fixed separately by Phase 6.J).

Phase 7 closes the loop : **detection → kernel drop**.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│  Internet                                                         │
│     │                                                              │
│     ↓  tcp 80 / 443                                                │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ Phase 7.B nft pre-mitm rate-limit                    │         │
│  │   table inet secubox_waf_ratelimit                   │         │
│  │   > 30 SYN/s from same IP → @offenders_v4 (5min TTL) │         │
│  │   subsequent packets → counter drop                  │         │
│  └──────────────────────────────────────────────────────┘         │
│     │                                                              │
│     ↓                                                              │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ HAProxy → backend mitmproxy_inspector                │         │
│  └──────────────────────────────────────────────────────┘         │
│     │                                                              │
│     ↓                                                              │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ Phase 7.B nginx honeypot routes                       │         │
│  │   /wp-admin /.env /.git/config /phpmyadmin /actuator  │         │
│  │   → 200 OK + log /var/log/nginx/honeypot.log          │         │
│  └──────────────────────────────────────────────────────┘         │
│     │                                                              │
│     ↓                                                              │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ mitmproxy WAF (LXC mitmproxy)                         │         │
│  │   secubox_waf.py                                      │         │
│  │   pattern match → threat_counts[ip].append()          │         │
│  │   count >= BAN_THRESHOLD (default 3)                  │         │
│  │     ↓                                                 │         │
│  │   _ban_via_crowdsec()  ← Phase 7.A                   │         │
│  └──────────────────────────────────────────────────────┘         │
│     │                                                              │
│     ↓  POST /v1/alerts (JWT Bearer)                                │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ socat bridge 10.100.0.1:8080 → 127.0.0.1:8080        │         │
│  │   (secubox-cs-bridge.service)                         │         │
│  └──────────────────────────────────────────────────────┘         │
│     │                                                              │
│     ↓                                                              │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ CrowdSec LAPI on host                                 │         │
│  │   insert Alert → Decision (ban N hours)               │         │
│  └──────────────────────────────────────────────────────┘         │
│     │                                                              │
│     ↓                                                              │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ crowdsec-firewall-bouncer (already existing)          │         │
│  │   poll every ~10s → add nft element                   │         │
│  └──────────────────────────────────────────────────────┘         │
│     │                                                              │
│     ↓                                                              │
│  ┌──────────────────────────────────────────────────────┐         │
│  │ nft table ip crowdsec                                 │         │
│  │   blacklist set, DROP at netdev/input                 │         │
│  └──────────────────────────────────────────────────────┘         │
└──────────────────────────────────────────────────────────────────┘
```

Round-trip end-to-end : **~12 seconds** live-verified on gk2.

---

## Phase 7.A — mitm WAF → CrowdSec bridge

### Setup

```bash
# On the host where CrowdSec runs :
sudo apt install socat   # required for the LXC bridge
sudo /usr/sbin/secubox-waf-cs-bridge-setup
# That script :
#   1. Installs secubox-cs-bridge.service (socat 10.100.0.1:8080 → 127.0.0.1:8080)
#   2. Registers a 'secubox-waf' machine via cscli machines add -f -
#   3. Writes /tmp/crowdsec.toml with the machine creds
#
# Then copy the config to where the WAF reads it :
sudo install -d -m 0750 /etc/secubox/waf
sudo install -m 0640 /tmp/crowdsec.toml /etc/secubox/waf/crowdsec.toml

# If WAF runs in LXC 'mitmproxy' :
sudo mkdir -p /var/lib/lxc/mitmproxy/rootfs/etc/secubox/waf
sudo install -m 0644 /tmp/crowdsec.toml \
    /var/lib/lxc/mitmproxy/rootfs/etc/secubox/waf/crowdsec.toml

# Restart :
sudo lxc-attach -n mitmproxy -- systemctl restart mitmproxy
```

The Debian postinst of `secubox-mitmproxy` does steps 1-3 automatically on
package install if cscli is present.

### Config file

`/etc/secubox/waf/crowdsec.toml` :

```toml
enabled          = true
url              = "http://10.100.0.1:8080"
machine_id       = "secubox-waf"
machine_password = "<from cscli machines add>"
duration         = "4h"
```

### Why machine auth (not bouncer)

CrowdSec LAPI splits routes by auth type :

| Auth      | Header          | Endpoints (relevant)             |
|-----------|-----------------|----------------------------------|
| Bouncer   | `X-Api-Key`     | `GET /v1/decisions/stream` (read only) |
| Watcher   | `Bearer JWT`    | `POST /v1/alerts`, `DELETE /v1/decisions` |

To **push** a ban, the WAF must auth as a watcher. We register a dedicated
machine `secubox-waf` so its decisions show up tagged with
`origin=secubox-waf` in the dashboard.

### JWT caching

`_cs_jwt()` caches the JWT for 25 min (LAPI default expiry is 30 min). On
HTTP 401, the cache is force-cleared so the next call refreshes.

### Verification

```bash
sudo cscli decisions list --origin secubox-waf
sudo nft list table ip crowdsec | grep <ip>
```

---

## Phase 7.A.2 — dashboard

`GET /api/v1/mitmproxy/waf/enforcement` (JWT-gated) returns :

```json
{
  "bridge_enabled": true,
  "bans_pushed": 142,
  "bans_failed": 0,
  "requests": 184320,
  "blocked": 51,
  "warnings": 230,
  "rate_limit_offenders": 4,
  "honeypot_hits_last_hour": 12,
  "recent_bans": [...],
  "recent_threats": [...]
}
```

Visualized at `/mitmproxy/threats.html` (= the "WAF Threats &
Enforcement" tab) — 6 KPI cards + 2 tables, auto-refresh /5s.

---

## Phase 7.B — pre-mitm nft rate-limit

Standalone `nft` table loaded at boot via
`secubox-waf-ratelimit.service` :

```
table inet secubox_waf_ratelimit {
    set offenders_v4 { type ipv4_addr; flags timeout; size 65535 }
    set whitelist_v4 { ... LAN/loopback ... }
    chain input {
        type filter hook input priority -10; policy accept;
        ip saddr @whitelist_v4 accept
        ip saddr @offenders_v4 counter drop
        tcp flags syn tcp dport { 80, 443 }
            limit rate over 30/second burst 50 packets
            add @offenders_v4 { ip saddr timeout 5m }
            log prefix "[secubox-rl] " counter drop
    }
}
```

**Self-healing** : entries auto-expire after 5 min. A polite scanner that
slows down will be unbanned automatically.

**Whitelist** : LAN (`10/8`, `172.16/12`, `192.168/16`), loopback. Real
browsers never come close to 30 conn/s per IP.

Watch :

```bash
sudo nft list set inet secubox_waf_ratelimit offenders_v4
sudo journalctl -k | grep secubox-rl
```

---

## Phase 7.B — honeypot nginx routes

`/etc/nginx/secubox-routes.d/honeypot.conf` :

```nginx
location ~ ^/(wp-admin|wp-login|wp-includes|wp-content|xmlrpc\.php)(/|$) {
    access_log /var/log/nginx/honeypot.log secubox_honeypot;
    return 200 "";
}
location ~ ^/(\.env|\.git/config|\.htaccess|\.htpasswd|composer\.json|package\.json|\.DS_Store)$ { ... }
location ~ ^/(phpmyadmin|pma|myadmin|adminer|server-status|server-info)(/|$) { ... }
location ~ ^/(actuator|management|api/v1/\.env|api/health|debug/pprof)(/|$) { ... }
location ~ ^/(autodiscover|ews/exchange|owa|powershell)(/|$) { ... }
```

Custom `secubox_honeypot` log_format :
```
$time_iso8601 $remote_addr "$request" "$http_user_agent" "$http_referer"
```

Why return 200 instead of 404 ? CrowdSec's `http-probing` scenario triggers
on **404s**, not 200s. A 404 honeypot would conflict with the existing
http-probing detection. Returning 200 + dedicated log lets the WAF count
repeat probes and feed CrowdSec via the Phase 7.A bridge.

If your site needs `/wp-admin` (you run WordPress), comment out that
location block.

---

## Phase 7.C — roadmap (not yet shipped)

* **eBPF/XDP kernel filter** : drop known-bad IPs in the kernel before
  HAProxy sees the packet. Replaces the Python WAF hot-path for IP-level
  filtering.
* **ModSecurity in HAProxy** : real WAF (OWASP CRS rules) replacing the
  Python pattern-match.
* **Federation** : push our local bans to CrowdSec Hub (contribute to the
  community blocklist), pull AlienVault OTX + Spamhaus DROP into nft sets.

Tracked in [issue #498](https://github.com/CyberMind-FR/secubox-deb/issues/498).

---

## Troubleshooting

### Bridge says "config present but disabled or incomplete"

Check `/etc/secubox/waf/crowdsec.toml` has all 4 required fields :
`enabled`, `url`, `machine_id`, `machine_password`.

### Bridge says "login HTTP 401"

The machine password is wrong. Re-run `secubox-waf-cs-bridge-setup`
(deletes + re-creates the machine with a fresh password).

### nft rate-limit never blocks

Verify the chain priority : `nft list table inet secubox_waf_ratelimit`
must show `priority filter - 10`. Other rules with priority -100 may
accept before us — adjust their priority or move the rule.

### Honeypot returns 404 instead of 200

The `honeypot.conf` location block isn't included by your vhost. Make
sure your vhost has `include /etc/nginx/secubox-routes.d/*.conf;`.

---

## See also

* [Architecture](Architecture)
* [API Reference](API-Reference)
* [R3 WireGuard install](R3-WireGuard-install)
* [FAQ Troubleshooting](FAQ-Troubleshooting)

🌐 SecuBox-Deb · CyberMind / Gérald Kerma · [cybermind.fr](https://cybermind.fr)
