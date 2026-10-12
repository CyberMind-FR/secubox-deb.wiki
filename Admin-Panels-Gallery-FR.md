<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# Galerie des pages d'administration

[EN](Admin-Panels-Gallery) | [**FR**](Admin-Panels-Gallery-FR) | **Aurora** | galerie des 37 pages d'administration refondues

> **Captures en DÉMONSTRATION.** Chaque image ci-dessous a été prise avec `?demo=1` : les données sont fictives et la page affiche elle-même un bandeau orange qui le dit. Aucune capture authentifiée d'une box réelle n'est publiée (adresses, noms d'appareils, empreintes). Les pages réelles affichent « — » quand une mesure manque.

## À quoi ça sert

Une entrée par page d'administration refondue dans le style commun **Aurora** : ce que la page montre, son fichier source dans le dépôt principal, et une capture bureau (1400 px) et mobile (420 px, `?embed=1`). Les règles qui produisent ces pages sont dans [[Aurora-Design-FR]].

## Index

- WAF — Vue d'ensemble (le modèle)
- WAF — Menaces
- WAF — Attaquants suivis
- WAF — Campagnes
- WAF — Surfaces
- WAF — Visites
- WAF — Historique
- DPI — Vue d'ensemble
- ndpid — Flux
- ndpid — Protocoles
- ndpid — Empreintes
- ndpid — Risques
- ndpid — Réglages
- SOC — Guardian
- SOC — Réseau en direct
- Threats
- Metrics — Vue d'ensemble
- Metrics — Sites
- Toolbox — Vue d'ensemble
- Toolbox — Clients
- Toolbox — Filtres MITM
- Toolbox — Cartographie sociale
- Toolbox — Pubs
- Toolbox — Tor
- Toolbox — Sentinelle
- Toolbox — Config
- Actor Intelligence — Renseignement
- Guardian (filtrage DNS)
- NAC — Appareils et zones
- Filtre web
- Ad Guard
- DNS Guard
- Anomalies réseau
- WireGuard
- Interceptor
- Modes réseau
- Caches de la box

## WAF — Vue d'ensemble (le modèle)

`packages/secubox-waf-ng/composants/waf/www/waf/vue.html`

Le modèle. Bandeau d'état, 6 tuiles, carte du monde (grille 60×120), évolution, répartition (donut), derniers événements, campagnes, leurres.

| Bureau | Mobile |
|---|---|
| ![WAF — Vue d'ensemble (le modèle) — bureau](images/aurora/waf-vue-bureau.webp) | ![WAF — Vue d'ensemble (le modèle) — mobile](images/aurora/waf-vue-mobile.webp) |

## WAF — Menaces

`packages/secubox-waf-ng/composants/waf/www/waf/menaces.html`

Tuiles de menaces, tableau d'événements à pastilles de gravité, deux anneaux (gravité, catégorie), origine des attaques, sites visés, détections comportementales.

| Bureau | Mobile |
|---|---|
| ![WAF — Menaces — bureau](images/aurora/waf-menaces-bureau.webp) | ![WAF — Menaces — mobile](images/aurora/waf-menaces-mobile.webp) |

## WAF — Attaquants suivis

`packages/secubox-waf-ng/composants/waf/www/waf/attaquants.html`

Classement en cartes avec nature de l'IP, jauge de sondes, catégories en pastilles, filtre/tri/recherche, frise des 10 plus actifs.

| Bureau | Mobile |
|---|---|
| ![WAF — Attaquants suivis — bureau](images/aurora/waf-attaquants-bureau.webp) | ![WAF — Attaquants suivis — mobile](images/aurora/waf-attaquants-mobile.webp) |

## WAF — Campagnes

`packages/secubox-waf-ng/composants/waf/www/waf/campagnes.html`

Une carte par campagne (empreinte, adresses, cible, catégories, état), frise chronologique SVG, répartitions.

| Bureau | Mobile |
|---|---|
| ![WAF — Campagnes — bureau](images/aurora/waf-campagnes-bureau.webp) | ![WAF — Campagnes — mobile](images/aurora/waf-campagnes-mobile.webp) |

## WAF — Surfaces

`packages/secubox-waf-ng/composants/waf/www/waf/surfaces.html`

Barres des surfaces sondées, carte des pays, comptes visés, leurres touchés, noms non servis.

| Bureau | Mobile |
|---|---|
| ![WAF — Surfaces — bureau](images/aurora/waf-surfaces-bureau.webp) | ![WAF — Surfaces — mobile](images/aurora/waf-surfaces-mobile.webp) |

## WAF — Visites

`packages/secubox-waf-ng/composants/waf/www/waf/visites.html`

Donuts types de client et systèmes, statuts HTTP par classe, vhosts, carte des pays.

| Bureau | Mobile |
|---|---|
| ![WAF — Visites — bureau](images/aurora/waf-visites-bureau.webp) | ![WAF — Visites — mobile](images/aurora/waf-visites-mobile.webp) |

## WAF — Historique

`packages/secubox-waf-ng/composants/waf/www/waf/historique.html`

Aires empilées par gravité, histogramme journalier avec pic et moyenne, sélecteur de période, meilleurs attaquants.

| Bureau | Mobile |
|---|---|
| ![WAF — Historique — bureau](images/aurora/waf-historique-bureau.webp) | ![WAF — Historique — mobile](images/aurora/waf-historique-mobile.webp) |

## DPI — Vue d'ensemble

`packages/secubox-dpi/www/dpi/vue.html`

Tuiles de trafic, flux appareils → usages, applications, appareils principaux.

| Bureau | Mobile |
|---|---|
| ![DPI — Vue d'ensemble — bureau](images/aurora/dpi-vue-bureau.webp) | ![DPI — Vue d'ensemble — mobile](images/aurora/dpi-vue-mobile.webp) |

## ndpid — Flux

`packages/secubox-dpi/composants/ndpid/www/ndpid/flux.html`

Tableau de flux filtrable et triable, risque en pastille, donut des protocoles, hôtes les plus actifs.

| Bureau | Mobile |
|---|---|
| ![ndpid — Flux — bureau](images/aurora/ndpid-flux-bureau.webp) | ![ndpid — Flux — mobile](images/aurora/ndpid-flux-mobile.webp) |

## ndpid — Protocoles

`packages/secubox-dpi/composants/ndpid/www/ndpid/protocoles.html`

Donut des protocoles, classement des applications (octets/flux), catégories, part chiffrée.

| Bureau | Mobile |
|---|---|
| ![ndpid — Protocoles — bureau](images/aurora/ndpid-protocoles-bureau.webp) | ![ndpid — Protocoles — mobile](images/aurora/ndpid-protocoles-mobile.webp) |

## ndpid — Empreintes

`packages/secubox-dpi/composants/ndpid/www/ndpid/empreintes.html`

Classement des empreintes TLS (hash court + copier), familles, SNI, confiance.

| Bureau | Mobile |
|---|---|
| ![ndpid — Empreintes — bureau](images/aurora/ndpid-empreintes-bureau.webp) | ![ndpid — Empreintes — mobile](images/aurora/ndpid-empreintes-mobile.webp) |

## ndpid — Risques

`packages/secubox-dpi/composants/ndpid/www/ndpid/risques.html`

Risques nDPI en français avec définition en infobulle, hôtes exposés, anneaux de gravité.

| Bureau | Mobile |
|---|---|
| ![ndpid — Risques — bureau](images/aurora/ndpid-risques-bureau.webp) | ![ndpid — Risques — mobile](images/aurora/ndpid-risques-mobile.webp) |

## ndpid — Réglages

`packages/secubox-dpi/composants/ndpid/www/ndpid/reglages.html`

Réglages affichés, actions démarrer/arrêter/redémarrer/mirred avec confirmation intégrée.

| Bureau | Mobile |
|---|---|
| ![ndpid — Réglages — bureau](images/aurora/ndpid-reglages-bureau.webp) | ![ndpid — Réglages — mobile](images/aurora/ndpid-reglages-mobile.webp) |

## SOC — Guardian

`packages/secubox-soc/www/soc/guardian.html`

Guardian (maquette « Mode Canari ») encadré dans le SOC : carte des attaques, catégories, canaris, état du mode.

| Bureau | Mobile |
|---|---|
| ![SOC — Guardian — bureau](images/aurora/soc-guardian-bureau.webp) | ![SOC — Guardian — mobile](images/aurora/soc-guardian-mobile.webp) |

## SOC — Réseau en direct

`packages/secubox-soc/www/soc/reseau.html`

Débit par interface sur 24 h (échelle commune, groupes Interfaces/Tunnels/Conteneurs), paquets écartés par catégorie.

| Bureau | Mobile |
|---|---|
| ![SOC — Réseau en direct — bureau](images/aurora/soc-reseau-bureau.webp) | ![SOC — Réseau en direct — mobile](images/aurora/soc-reseau-mobile.webp) |

## Threats

`packages/secubox-threats/www/threats/index.html`

Chronologie 24 h empilée, jauge et classement du score, alertes, IOC, incidents, flux de renseignement.

| Bureau | Mobile |
|---|---|
| ![Threats — bureau](images/aurora/threats-bureau.webp) | ![Threats — mobile](images/aurora/threats-mobile.webp) |

## Metrics — Vue d'ensemble

`packages/secubox-metrics/www/metrics/index.html`

Santé globale, jauges CPU/mémoire/disque, courbes 24 h, services, connexions, trafic WAF, certificats.

| Bureau | Mobile |
|---|---|
| ![Metrics — Vue d'ensemble — bureau](images/aurora/metrics-index-bureau.webp) | ![Metrics — Vue d'ensemble — mobile](images/aurora/metrics-index-mobile.webp) |

## Metrics — Sites

`packages/secubox-metrics/www/metrics/vhosts.html`

Classement des sites trié/filtré, donut des statuts, histogramme par jour, détail d'un site, certificats.

| Bureau | Mobile |
|---|---|
| ![Metrics — Sites — bureau](images/aurora/metrics-vhosts-bureau.webp) | ![Metrics — Sites — mobile](images/aurora/metrics-vhosts-mobile.webp) |

## Toolbox — Vue d'ensemble

`packages/secubox-toolbox/www/toolbox/apercu.html`

Niveau R actif, clients, flux interceptés, pubs bloquées, débit réseau, détections de la sentinelle.

| Bureau | Mobile |
|---|---|
| ![Toolbox — Vue d'ensemble — bureau](images/aurora/toolbox-apercu-bureau.webp) | ![Toolbox — Vue d'ensemble — mobile](images/aurora/toolbox-apercu-mobile.webp) |

## Toolbox — Clients

`packages/secubox-toolbox/www/toolbox/clients.html`

Cartes clients avec niveau R, donut par niveau, filtres ; remise à zéro avec confirmation intégrée.

| Bureau | Mobile |
|---|---|
| ![Toolbox — Clients — bureau](images/aurora/toolbox-clients-bureau.webp) | ![Toolbox — Clients — mobile](images/aurora/toolbox-clients-mobile.webp) |

## Toolbox — Filtres MITM

`packages/secubox-toolbox/www/toolbox/filtres.html`

Règles de filtrage (activer/supprimer), splice whitelist, propositions auto-apprises.

| Bureau | Mobile |
|---|---|
| ![Toolbox — Filtres MITM — bureau](images/aurora/toolbox-filtres-bureau.webp) | ![Toolbox — Filtres MITM — mobile](images/aurora/toolbox-filtres-mobile.webp) |

## Toolbox — Cartographie sociale

`packages/secubox-toolbox/www/toolbox/social.html`

Graphe SVG réseau → fournisseurs, classement des trackers, appareils exposés, quarantaine.

| Bureau | Mobile |
|---|---|
| ![Toolbox — Cartographie sociale — bureau](images/aurora/toolbox-social-bureau.webp) | ![Toolbox — Cartographie sociale — mobile](images/aurora/toolbox-social-mobile.webp) |

## Toolbox — Pubs

`packages/secubox-toolbox/www/toolbox/pubs.html`

Blocage publicitaire : taux, régies, domaines appris, candidats, interrupteur Ad-Guard.

| Bureau | Mobile |
|---|---|
| ![Toolbox — Pubs — bureau](images/aurora/toolbox-pubs-bureau.webp) | ![Toolbox — Pubs — mobile](images/aurora/toolbox-pubs-mobile.webp) |

## Toolbox — Tor

`packages/secubox-toolbox/www/toolbox/tor.html`

Circuit (schéma indicatif), pays de sortie, clients VPN, ponts, vérification de fuite, émancipation.

| Bureau | Mobile |
|---|---|
| ![Toolbox — Tor — bureau](images/aurora/toolbox-tor-bureau.webp) | ![Toolbox — Tor — mobile](images/aurora/toolbox-tor-mobile.webp) |

## Toolbox — Sentinelle

`packages/secubox-toolbox/www/toolbox/sentinelle.html`

Capteur, verdicts, répartition par type, chronologie, C2 appris (action « ignorer »).

| Bureau | Mobile |
|---|---|
| ![Toolbox — Sentinelle — bureau](images/aurora/toolbox-sentinelle-bureau.webp) | ![Toolbox — Sentinelle — mobile](images/aurora/toolbox-sentinelle-mobile.webp) |

## Toolbox — Config

`packages/secubox-toolbox/www/toolbox/config.html`

Configuration affichée (jamais de clé privée), certificats, politiques, exports.

| Bureau | Mobile |
|---|---|
| ![Toolbox — Config — bureau](images/aurora/toolbox-config-bureau.webp) | ![Toolbox — Config — mobile](images/aurora/toolbox-config-mobile.webp) |

## Actor Intelligence — Renseignement

`packages/secubox-webos/www/actor-intelligence/index.html`

Renseignement : acteurs, scores, modes, carte et tuiles sur les mêmes jetons.

| Bureau | Mobile |
|---|---|
| ![Actor Intelligence — Renseignement — bureau](images/aurora/actor-bureau.webp) | ![Actor Intelligence — Renseignement — mobile](images/aurora/actor-mobile.webp) |

## Guardian (filtrage DNS)

`packages/secubox-ad-guard/www/guardian/index.html`

Tableau de bord du filtrage DNS : tuiles, requêtes 24 h, types bloqués, appareils.

| Bureau | Mobile |
|---|---|
| ![Guardian (filtrage DNS) — bureau](images/aurora/guardian-bureau.webp) | ![Guardian (filtrage DNS) — mobile](images/aurora/guardian-mobile.webp) |

## NAC — Appareils et zones

`packages/secubox-nac/www/nac/index.html`

Tuiles filtres (état, zone, connexion), appareils réels agrégés (NAC, DPI, DNS, Toolbox), comportement des zones, noms et services Bonjour.

| Bureau | Mobile |
|---|---|
| ![NAC — Appareils et zones — bureau](images/aurora/nac-bureau.webp) | ![NAC — Appareils et zones — mobile](images/aurora/nac-mobile.webp) |

## Filtre web

`packages/secubox-webfilter/www/webfilter/index.html`

Observation par catégorie, profils, exceptions par appareil, domaines toujours bloqués, application différée.

| Bureau | Mobile |
|---|---|
| ![Filtre web — bureau](images/aurora/webfilter-bureau.webp) | ![Filtre web — mobile](images/aurora/webfilter-mobile.webp) |

## Ad Guard

`packages/secubox-ad-guard/www/ad-guard/index.html`

Filtrage DNS : tuiles, requêtes, familles de domaines, blocage différé, confirmations intégrées.

| Bureau | Mobile |
|---|---|
| ![Ad Guard — bureau](images/aurora/ad-guard-bureau.webp) | ![Ad Guard — mobile](images/aurora/ad-guard-mobile.webp) |

## DNS Guard

`packages/secubox-dns-guard/www/dns-guard/index.html`

Garde DNS : anomalies, résolveur, état et actions.

| Bureau | Mobile |
|---|---|
| ![DNS Guard — bureau](images/aurora/dns-guard-bureau.webp) | ![DNS Guard — mobile](images/aurora/dns-guard-mobile.webp) |

## Anomalies réseau

`packages/secubox-dns-guard/composants/network-anomaly/www/network-anomaly/index.html`

Débits mesurés, lignes de base automatiques, classement des anomalies et détail.

| Bureau | Mobile |
|---|---|
| ![Anomalies réseau — bureau](images/aurora/network-anomaly-bureau.webp) | ![Anomalies réseau — mobile](images/aurora/network-anomaly-mobile.webp) |

## WireGuard

`packages/secubox-wireguard/www/wireguard/index.html`

Tunnels dépliables, pairs, trafic par tunnel, ajout de pair, confirmation avant de descendre un tunnel d'administration.

| Bureau | Mobile |
|---|---|
| ![WireGuard — bureau](images/aurora/wireguard-bureau.webp) | ![WireGuard — mobile](images/aurora/wireguard-mobile.webp) |

## Interceptor

`packages/secubox-interceptor/www/interceptor/index.html`

Supervision de l'inspection : moteurs sbxmitm et sbxwaf, activité, classes nDPI, cartes des entrées et sorties, exclusions.

| Bureau | Mobile |
|---|---|
| ![Interceptor — bureau](images/aurora/interceptor-bureau.webp) | ![Interceptor — mobile](images/aurora/interceptor-mobile.webp) |

## Modes réseau

`packages/secubox-netmodes/www/netmodes/index.html`

Mode jamais inventé (« inconnu »), interfaces, sortie Internet lue dans la route par défaut, détection matérielle, application confirmée.

| Bureau | Mobile |
|---|---|
| ![Modes réseau — bureau](images/aurora/netmodes-bureau.webp) | ![Modes réseau — mobile](images/aurora/netmodes-mobile.webp) |

## Caches de la box

`packages/secubox-cdn/www/cdn/index.html`

Taille, fichiers et activité de chaque cache réel de /var/cache/secubox ; dossier fermé = tiret ; politiques non appliquées signalées.

| Bureau | Mobile |
|---|---|
| ![Caches de la box — bureau](images/aurora/cdn-bureau.webp) | ![Caches de la box — mobile](images/aurora/cdn-mobile.webp) |

## Voir aussi

- [[Aurora-Design-FR]] — le design system derrière ces pages
- [[WAF-FR]] — sbxwaf, le WAF dont relèvent les sept premières pages
- [[ToolBox]] — les pages du Toolbox
- [[DPI-Vivant]] — DPI en direct
- [[Profils]] — quel profil embarque quelles pages
- [[Webfilter-FR]] · [[Interceptor-FR]] · [[Network-Modes-FR]] · [[Caches-and-Mirrors-FR]] — les pages ajoutées dans ce lot
