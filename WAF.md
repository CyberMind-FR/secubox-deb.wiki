<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# sbxwaf — the standalone WAF 🛡️

**[EN](WAF)** | [FR](WAF-FR) | **🟡 WALL** | sovereign application firewall

> Pattern matched, ban applied in the kernel. No third-party service sits in the
> decision path.

## What changed

Until August 2026 the blocking chain went through CrowdSec: local detection,
community reputation, then a bouncer translating the decision into a rule.
`sbxwaf` now decides and enforces on its own.

This is not a technical rejection. CrowdSec carried months of production and
community detection did real work. Three things tipped the balance:

- **a third party in the decision path** — if it stops, nothing bans any more,
  and that happened silently;
- **load cost** on a constrained ARM board — the reference box went from a load
  of 15–22 down to 5–7 once it was stopped;
- **reciprocity** of the shared intelligence, which no longer held over time.

## How it bans

```
request → sbxwaf → pattern → nft set (waf_ban / waf_ban6)
                              ↑
                       chain waf_drop, hook input, priority -100
                       ip saddr @waf_ban counter drop
```

The chain is the part that matters. A populated nft set that no rule references
blocks nothing — it is a list with no doorman. `sbxwaf` therefore creates the
chain and both rules at startup, preceded by a `flush chain`: `add rule` is not
idempotent, and without the flush every restart stacked a duplicate.

Measured on the reference box:

| Metric | Value |
|---|---|
| Banned addresses | 115 IPv4 + 2 IPv6 |
| Packets dropped by the kernel | 12,545 |
| Traffic turned away | 878 KB |
| Rule categories | 25 |
| Behavioural detections | 4 |

## Per-vhost anti-robots

48 named robots (search engines, AI harvesters, SEO tools) plus generic
patterns. Three paths are **always** served, even to a banned robot:
`/robots.txt`, `/favicon.ico` and `/.well-known/`. Blocking `robots.txt` would
stop the robot from ever learning it is unwelcome.

The Vhost panel checkbox is labelled **Anti-robots**: ticked means blocked.

## Beyond HTTP: sbx-authwatch

A WAF only sees the web. `sbx-authwatch` reads SSH, SMTP and IMAP — both the
systemd journal and plain files — and writes into **the same ban set and the
same threat log**. This is the correlation CrowdSec used to provide, rebuilt
locally.

- Patterns written from real production log lines, not from upstream docs.
- **Campaign** detection (keyed on the targeted account) and **non-existent
  account** detection — an attempt against a domain nobody uses is an attack,
  not a typo.
- **10 decoy ports**. By default a decoy records and stays quiet. With
  `--leurre-bannieres` it sends a *static* greeting — SSH, SMTP, FTP and VNC
  announce themselves first — and captures the client's first frame **without
  ever interpreting it**. The old rule still holds: we never implement a
  protocol. Writing a compiled constant and discarding what we read produces no
  implementation flaw, because the flaw always comes from interpretation.
  Bounded by a short deadline, a byte cap and a concurrency cap.
- Declarative per-service filters in `/etc/secubox/authwatch/services.json` — a
  service without a verified pattern stays `"actif": false` with the reason
  written down, rather than shipping a guessed pattern.

## Decoys and watermarks

An unrouted host used to get a mute **421**. The scanner concluded "nothing
here" and left — so we only ever saw its *first* probe, when it is the sequence
that identifies the tool. With `--honeypot` it gets a plausible, **inert** page
instead, and keeps going.

Three invariants, none negotiable:

1. **No real service is involved.** The decoy lives only in the space the box
   serves to nobody, and proxies nothing.
2. **Nothing is executed, nothing is read from disk.** Bodies are compiled
   constants; the only attacker-supplied value that reappears is the host name,
   escaped.
3. **No protocol is imitated.** `sbxwaf` already terminates HTTP — serving a
   static body adds no parsing surface.

**Learning only**: no ban, no block follows. The LAN and first-party names keep
their 421 — a name of ours that is simply not wired belongs to one of our users,
and a fake "site under construction" would lie to them where the 421 was merely
terse.

### The watermark

Every seeded body carries a self-verifying mark — `random ‖ HMAC-SHA256(secret,
random)`. We recognise one of our marks **anywhere** (a login attempt, a request
body, another vhost, weeks later) without keeping any table, and nobody can
forge one. The mark travels *embedded* in the fake value — a 64-character AWS
key, a 40-character commit hash — so the search slides a window rather than
looking for an isolated token.

### Recognise, then simulate

A bounded "theatre" remembers scenes in progress. An actor who **replays** a mark
we seeded gets what that mark promises, and carries on revealing its kit. POST is
accepted for exactly this reason — replaying a fake credential *is* a POST — with
the body read up to 8 KiB and **never parsed**.

### Bait paths on real vhosts

A 404 from a real vhost on an intrinsic bait path (`.env`, `.git`,
credentials…) becomes a decoy — but only **after** the service has answered, so
no legitimate path can ever be shadowed. An ordinary 404 is never touched:
turning a real site's dead links into fake pages would mislead its visitors.

The block page no longer announces the product on those paths. It used to say
"SecuBox" four times, "WAF" twice and "sbxwaf" once inside a 403 — the single
most useful thing a scanner learns during reconnaissance. **The protection is
unchanged**: the request is still blocked, and the ban decision and threat log
happen upstream. Only the page changes, and only on a bait path — an SQL
injection keeps its 403.

## Watching it work

`https://waf.<box>/` — LAN only. Attackers, countries, names not resolved by any
existing vhost, behavioural detections, targeted accounts, decoys hit, and
per-category effectiveness. Charts are inline SVG, no external library.

## Notes

- The `crowdsec` package may stay installed; it is simply stopped and disabled
  at boot.
- `secubox-blacklist-sync` and `secubox-threatmesh-bridge` depend on it through
  `Requisite=`: without CrowdSec they do not start, instead of failing in a loop.
