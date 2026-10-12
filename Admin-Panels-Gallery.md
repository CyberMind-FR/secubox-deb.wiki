<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# Admin Panels Gallery

[**EN**](Admin-Panels-Gallery) | [FR](Admin-Panels-Gallery-FR) | **Aurora** | gallery of the 37 redesigned administration pages

> **DEMONSTRATION screenshots.** Every image below was captured with `?demo=1`: the data is fictitious and the page itself shows an orange banner saying so. No authenticated capture of a real box is published (addresses, device names, fingerprints). Real pages show "—" where a measurement is missing.

## What this page is for

One entry per administration page redesigned in the common **Aurora** style: what the page shows, its source file in the main repository, and a desktop (1400 px) and mobile (420 px, `?embed=1`) capture. The rules behind these pages are in [[Aurora-Design]].

## Index

- WAF — Overview (the model)
- WAF — Threats
- WAF — Tracked attackers
- WAF — Campaigns
- WAF — Surfaces
- WAF — Visits
- WAF — History
- DPI — Overview
- ndpid — Flows
- ndpid — Protocols
- ndpid — Fingerprints
- ndpid — Risks
- ndpid — Settings
- SOC — Guardian
- SOC — Live network
- Threats
- Metrics — Overview
- Metrics — Sites
- Toolbox — Overview
- Toolbox — Clients
- Toolbox — MITM filters
- Toolbox — Social map
- Toolbox — Ads
- Toolbox — Tor
- Toolbox — Sentinel
- Toolbox — Config
- Actor Intelligence
- Guardian (DNS filtering)
- NAC — Devices and zones
- Web filter
- Ad Guard
- DNS Guard
- Network anomalies
- WireGuard
- Interceptor
- Network modes
- Box caches

## WAF — Overview (the model)

`packages/secubox-waf-ng/composants/waf/www/waf/vue.html`

The model page. Status banner, 6 tiles, world map (60x120 grid), trend, breakdown (donut), latest events, campaigns, decoys.

| Desktop | Mobile |
|---|---|
| ![WAF — Overview (the model) — desktop](images/aurora/waf-vue-bureau.webp) | ![WAF — Overview (the model) — mobile](images/aurora/waf-vue-mobile.webp) |

## WAF — Threats

`packages/secubox-waf-ng/composants/waf/www/waf/menaces.html`

Threat tiles, event table with severity badges, two rings (severity, category), attack origin, targeted sites, behavioural detections.

| Desktop | Mobile |
|---|---|
| ![WAF — Threats — desktop](images/aurora/waf-menaces-bureau.webp) | ![WAF — Threats — mobile](images/aurora/waf-menaces-mobile.webp) |

## WAF — Tracked attackers

`packages/secubox-waf-ng/composants/waf/www/waf/attaquants.html`

Ranking as cards with IP nature, probe gauge, category badges, filter/sort/search, strip of the 10 most active.

| Desktop | Mobile |
|---|---|
| ![WAF — Tracked attackers — desktop](images/aurora/waf-attaquants-bureau.webp) | ![WAF — Tracked attackers — mobile](images/aurora/waf-attaquants-mobile.webp) |

## WAF — Campaigns

`packages/secubox-waf-ng/composants/waf/www/waf/campagnes.html`

One card per campaign (fingerprint, addresses, target, categories, state), SVG timeline, breakdowns.

| Desktop | Mobile |
|---|---|
| ![WAF — Campaigns — desktop](images/aurora/waf-campagnes-bureau.webp) | ![WAF — Campaigns — mobile](images/aurora/waf-campagnes-mobile.webp) |

## WAF — Surfaces

`packages/secubox-waf-ng/composants/waf/www/waf/surfaces.html`

Bars of probed surfaces, country map, targeted accounts, decoys hit, names not served.

| Desktop | Mobile |
|---|---|
| ![WAF — Surfaces — desktop](images/aurora/waf-surfaces-bureau.webp) | ![WAF — Surfaces — mobile](images/aurora/waf-surfaces-mobile.webp) |

## WAF — Visits

`packages/secubox-waf-ng/composants/waf/www/waf/visites.html`

Donuts for client types and systems, HTTP status by class, vhosts, country map.

| Desktop | Mobile |
|---|---|
| ![WAF — Visits — desktop](images/aurora/waf-visites-bureau.webp) | ![WAF — Visits — mobile](images/aurora/waf-visites-mobile.webp) |

## WAF — History

`packages/secubox-waf-ng/composants/waf/www/waf/historique.html`

Stacked areas by severity, daily histogram with peak and average, period selector, top attackers.

| Desktop | Mobile |
|---|---|
| ![WAF — History — desktop](images/aurora/waf-historique-bureau.webp) | ![WAF — History — mobile](images/aurora/waf-historique-mobile.webp) |

## DPI — Overview

`packages/secubox-dpi/www/dpi/vue.html`

Traffic tiles, devices-to-uses flow, applications, top devices.

| Desktop | Mobile |
|---|---|
| ![DPI — Overview — desktop](images/aurora/dpi-vue-bureau.webp) | ![DPI — Overview — mobile](images/aurora/dpi-vue-mobile.webp) |

## ndpid — Flows

`packages/secubox-dpi/composants/ndpid/www/ndpid/flux.html`

Filterable, sortable flow table, risk as a badge, protocol donut, most active hosts.

| Desktop | Mobile |
|---|---|
| ![ndpid — Flows — desktop](images/aurora/ndpid-flux-bureau.webp) | ![ndpid — Flows — mobile](images/aurora/ndpid-flux-mobile.webp) |

## ndpid — Protocols

`packages/secubox-dpi/composants/ndpid/www/ndpid/protocoles.html`

Protocol donut, application ranking (bytes/flows), categories, encrypted share.

| Desktop | Mobile |
|---|---|
| ![ndpid — Protocols — desktop](images/aurora/ndpid-protocoles-bureau.webp) | ![ndpid — Protocols — mobile](images/aurora/ndpid-protocoles-mobile.webp) |

## ndpid — Fingerprints

`packages/secubox-dpi/composants/ndpid/www/ndpid/empreintes.html`

TLS fingerprint ranking (short hash + copy), families, SNI, confidence.

| Desktop | Mobile |
|---|---|
| ![ndpid — Fingerprints — desktop](images/aurora/ndpid-empreintes-bureau.webp) | ![ndpid — Fingerprints — mobile](images/aurora/ndpid-empreintes-mobile.webp) |

## ndpid — Risks

`packages/secubox-dpi/composants/ndpid/www/ndpid/risques.html`

nDPI risks in plain language with a tooltip definition, exposed hosts, severity rings.

| Desktop | Mobile |
|---|---|
| ![ndpid — Risks — desktop](images/aurora/ndpid-risques-bureau.webp) | ![ndpid — Risks — mobile](images/aurora/ndpid-risques-mobile.webp) |

## ndpid — Settings

`packages/secubox-dpi/composants/ndpid/www/ndpid/reglages.html`

Displayed settings, start/stop/restart/mirred actions with in-page confirmation.

| Desktop | Mobile |
|---|---|
| ![ndpid — Settings — desktop](images/aurora/ndpid-reglages-bureau.webp) | ![ndpid — Settings — mobile](images/aurora/ndpid-reglages-mobile.webp) |

## SOC — Guardian

`packages/secubox-soc/www/soc/guardian.html`

Guardian ("Canary Mode" mock-up) framed inside the SOC: attack map, categories, canaries, mode state.

| Desktop | Mobile |
|---|---|
| ![SOC — Guardian — desktop](images/aurora/soc-guardian-bureau.webp) | ![SOC — Guardian — mobile](images/aurora/soc-guardian-mobile.webp) |

## SOC — Live network

`packages/secubox-soc/www/soc/reseau.html`

Per-interface throughput over 24 h (common scale, Interfaces/Tunnels/Containers groups), dropped packets by category.

| Desktop | Mobile |
|---|---|
| ![SOC — Live network — desktop](images/aurora/soc-reseau-bureau.webp) | ![SOC — Live network — mobile](images/aurora/soc-reseau-mobile.webp) |

## Threats

`packages/secubox-threats/www/threats/index.html`

Stacked 24 h timeline, score gauge and ranking, alerts, IOCs, incidents, intelligence feeds.

| Desktop | Mobile |
|---|---|
| ![Threats — desktop](images/aurora/threats-bureau.webp) | ![Threats — mobile](images/aurora/threats-mobile.webp) |

## Metrics — Overview

`packages/secubox-metrics/www/metrics/index.html`

Overall health, CPU/memory/disk gauges, 24 h curves, services, connections, WAF traffic, certificates.

| Desktop | Mobile |
|---|---|
| ![Metrics — Overview — desktop](images/aurora/metrics-index-bureau.webp) | ![Metrics — Overview — mobile](images/aurora/metrics-index-mobile.webp) |

## Metrics — Sites

`packages/secubox-metrics/www/metrics/vhosts.html`

Sortable, filterable site ranking, status donut, per-day histogram, site detail, certificates.

| Desktop | Mobile |
|---|---|
| ![Metrics — Sites — desktop](images/aurora/metrics-vhosts-bureau.webp) | ![Metrics — Sites — mobile](images/aurora/metrics-vhosts-mobile.webp) |

## Toolbox — Overview

`packages/secubox-toolbox/www/toolbox/apercu.html`

Active R level, clients, intercepted flows, blocked ads, network throughput, sentinel detections.

| Desktop | Mobile |
|---|---|
| ![Toolbox — Overview — desktop](images/aurora/toolbox-apercu-bureau.webp) | ![Toolbox — Overview — mobile](images/aurora/toolbox-apercu-mobile.webp) |

## Toolbox — Clients

`packages/secubox-toolbox/www/toolbox/clients.html`

Client cards with R level, donut by level, filters; reset with in-page confirmation.

| Desktop | Mobile |
|---|---|
| ![Toolbox — Clients — desktop](images/aurora/toolbox-clients-bureau.webp) | ![Toolbox — Clients — mobile](images/aurora/toolbox-clients-mobile.webp) |

## Toolbox — MITM filters

`packages/secubox-toolbox/www/toolbox/filtres.html`

Filtering rules (enable/delete), splice whitelist, auto-learned proposals.

| Desktop | Mobile |
|---|---|
| ![Toolbox — MITM filters — desktop](images/aurora/toolbox-filtres-bureau.webp) | ![Toolbox — MITM filters — mobile](images/aurora/toolbox-filtres-mobile.webp) |

## Toolbox — Social map

`packages/secubox-toolbox/www/toolbox/social.html`

SVG graph network to providers, tracker ranking, exposed devices, quarantine.

| Desktop | Mobile |
|---|---|
| ![Toolbox — Social map — desktop](images/aurora/toolbox-social-bureau.webp) | ![Toolbox — Social map — mobile](images/aurora/toolbox-social-mobile.webp) |

## Toolbox — Ads

`packages/secubox-toolbox/www/toolbox/pubs.html`

Ad blocking: rate, ad networks, learned domains, candidates, Ad-Guard switch.

| Desktop | Mobile |
|---|---|
| ![Toolbox — Ads — desktop](images/aurora/toolbox-pubs-bureau.webp) | ![Toolbox — Ads — mobile](images/aurora/toolbox-pubs-mobile.webp) |

## Toolbox — Tor

`packages/secubox-toolbox/www/toolbox/tor.html`

Circuit (indicative diagram), exit countries, VPN clients, bridges, leak check, emancipation.

| Desktop | Mobile |
|---|---|
| ![Toolbox — Tor — desktop](images/aurora/toolbox-tor-bureau.webp) | ![Toolbox — Tor — mobile](images/aurora/toolbox-tor-mobile.webp) |

## Toolbox — Sentinel

`packages/secubox-toolbox/www/toolbox/sentinelle.html`

Sensor, verdicts, breakdown by type, timeline, learned C2 ("ignore" action).

| Desktop | Mobile |
|---|---|
| ![Toolbox — Sentinel — desktop](images/aurora/toolbox-sentinelle-bureau.webp) | ![Toolbox — Sentinel — mobile](images/aurora/toolbox-sentinelle-mobile.webp) |

## Toolbox — Config

`packages/secubox-toolbox/www/toolbox/config.html`

Displayed configuration (never a private key), certificates, policies, exports.

| Desktop | Mobile |
|---|---|
| ![Toolbox — Config — desktop](images/aurora/toolbox-config-bureau.webp) | ![Toolbox — Config — mobile](images/aurora/toolbox-config-mobile.webp) |

## Actor Intelligence

`packages/secubox-webos/www/actor-intelligence/index.html`

Intelligence: actors, scores, modes, map and tiles on the same tokens.

| Desktop | Mobile |
|---|---|
| ![Actor Intelligence — desktop](images/aurora/actor-bureau.webp) | ![Actor Intelligence — mobile](images/aurora/actor-mobile.webp) |

## Guardian (DNS filtering)

`packages/secubox-ad-guard/www/guardian/index.html`

DNS filtering dashboard: tiles, 24 h queries, blocked types, devices.

| Desktop | Mobile |
|---|---|
| ![Guardian (DNS filtering) — desktop](images/aurora/guardian-bureau.webp) | ![Guardian (DNS filtering) — mobile](images/aurora/guardian-mobile.webp) |

## NAC — Devices and zones

`packages/secubox-nac/www/nac/index.html`

Filter tiles (state, zone, connection), real devices aggregated (NAC, DPI, DNS, Toolbox), zone behaviour, Bonjour names and services.

| Desktop | Mobile |
|---|---|
| ![NAC — Devices and zones — desktop](images/aurora/nac-bureau.webp) | ![NAC — Devices and zones — mobile](images/aurora/nac-mobile.webp) |

## Web filter

`packages/secubox-webfilter/www/webfilter/index.html`

Observation by category, profiles, per-device exceptions, always-blocked domains, deferred application.

| Desktop | Mobile |
|---|---|
| ![Web filter — desktop](images/aurora/webfilter-bureau.webp) | ![Web filter — mobile](images/aurora/webfilter-mobile.webp) |

## Ad Guard

`packages/secubox-ad-guard/www/ad-guard/index.html`

DNS filtering: tiles, queries, domain families, deferred blocking, inline confirmations.

| Desktop | Mobile |
|---|---|
| ![Ad Guard — desktop](images/aurora/ad-guard-bureau.webp) | ![Ad Guard — mobile](images/aurora/ad-guard-mobile.webp) |

## DNS Guard

`packages/secubox-dns-guard/www/dns-guard/index.html`

DNS guard: anomalies, resolver, state and actions.

| Desktop | Mobile |
|---|---|
| ![DNS Guard — desktop](images/aurora/dns-guard-bureau.webp) | ![DNS Guard — mobile](images/aurora/dns-guard-mobile.webp) |

## Network anomalies

`packages/secubox-dns-guard/composants/network-anomaly/www/network-anomaly/index.html`

Measured rates, automatic baselines, anomaly ranking and detail.

| Desktop | Mobile |
|---|---|
| ![Network anomalies — desktop](images/aurora/network-anomaly-bureau.webp) | ![Network anomalies — mobile](images/aurora/network-anomaly-mobile.webp) |

## WireGuard

`packages/secubox-wireguard/www/wireguard/index.html`

Collapsible tunnels, peers, traffic per tunnel, peer creation, confirmation before taking an administration tunnel down.

| Desktop | Mobile |
|---|---|
| ![WireGuard — desktop](images/aurora/wireguard-bureau.webp) | ![WireGuard — mobile](images/aurora/wireguard-mobile.webp) |

## Interceptor

`packages/secubox-interceptor/www/interceptor/index.html`

Inspection supervision: sbxmitm and sbxwaf engines, activity, nDPI classes, input and output maps, exclusions.

| Desktop | Mobile |
|---|---|
| ![Interceptor — desktop](images/aurora/interceptor-bureau.webp) | ![Interceptor — mobile](images/aurora/interceptor-mobile.webp) |

## Network modes

`packages/secubox-netmodes/www/netmodes/index.html`

Mode never invented ("unknown"), interfaces, Internet exit read from the default route, hardware detection, confirmed application.

| Desktop | Mobile |
|---|---|
| ![Network modes — desktop](images/aurora/netmodes-bureau.webp) | ![Network modes — mobile](images/aurora/netmodes-mobile.webp) |

## Box caches

`packages/secubox-cdn/www/cdn/index.html`

Size, files and activity of each real cache under /var/cache/secubox; closed folder = dash; unapplied policies flagged.

| Desktop | Mobile |
|---|---|
| ![Box caches — desktop](images/aurora/cdn-bureau.webp) | ![Box caches — mobile](images/aurora/cdn-mobile.webp) |

## See also

- [[Aurora-Design]] — the design system behind these pages
- [[WAF]] — sbxwaf, the WAF the first seven pages belong to
- [[ToolBox]] — the Toolbox pages
- [[DPI-Vivant]] — live DPI
- [[Profils]] — which profile ships which pages
- [[Webfilter]] · [[Interceptor]] · [[Network-Modes]] · [[Caches-and-Mirrors]] — the pages added in this batch
