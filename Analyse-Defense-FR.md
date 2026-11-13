<!--
  SPDX-License-Identifier: LicenseRef-CMSD-1.0
  Copyright (c) 2026 CyberMind — Gérald Kerma <devel@cybermind.fr>
  Source-Disclosed License — All rights reserved except as expressly granted.
  See LICENCE-CMSD-1.0.md for terms.
-->

# Défense : WAF, DNS et maillage — analyse et évolution 🛡️

**[FR](Analyse-Defense-FR)** | **🟡 WALL** · **🟣 MIND** · **🔵 MESH** | relevé du 2026-11-13 sur gk2, gk6, gk7

> Chaque box se défend bien seule. Le maillage, lui, ne partage presque rien : c'est là qu'est le gain.

---

## En bref

- **WAF** : sbxwaf bannit beaucoup et vite (2 187 bans en 24 h sur gk2, 1 018 IP), avec des leurres et une intelligence
  par acteur que l'outil de référence du marché n'a pas. Il lui manque des **scénarios déclaratifs**, un **schéma
  d'événements commun** et une **durée progressive** pour tous les bans.
- **DNS** : 610 922 domaines bloqués après compilation ; TV Privacy bloque 11,9 % des requêtes des TV suivies. Tous les
  **apprentissages locaux** (autolearn, DGA, légitimes, règles TV) restent sur leur box.
- **Maillage** : un seul jeu circule, les indices TV (38 domaines publiés par gk2) — et ils ne s'appliquent nulle part
  (gk6 et gk7 n'ont pas de TV suivie ; gk7 ne reçoit pas gk2). La fédération des bans est **vide** : son producteur
  automatique a disparu avec l'ancien pont, retiré.
- **Proposition** : *waf-ng 2.0* (scénarios, décisions unifiées, API locale) et *ThreatMesh 2* (bans et apprentissages
  signés dans le maillage, pondérés, jamais imposés à l'aveugle).

---

## 🟡 WAF : waf-ng face à CrowdSec

| Capacité | waf-ng (SecuBox) | CrowdSec | Écart |
|---|---|---|---|
| Inspection HTTP | sbxwaf en Go, en ligne, avant nginx ; 22 catégories, 158 motifs maison + détecteurs Go (roundcube, nextcloud, PHP) | composant AppSec, règles WAF | **avance** : en ligne, sans dépendance |
| Détection comportementale | fenêtres glissantes (3 hits / 300 s ; authwatch 6 points / 10 min), anomalies d'hôte, profileur de campagnes, empreinte d'outil, robots vérifiés | **scénarios YAML à seau percé** (capacité, débit de fuite, regroupement par IP), seaux déclencheurs et compteurs | **manque** : scénarios déclaratifs |
| Analyse de journaux | authwatch : SSH, SMTP/SASL, IMAP/POP3, gitea, nextcloud (filtres déclaratifs) | parseurs normalisés pour des dizaines de services | **manque** : schéma d'événements commun |
| Leurres | hôte non routé, chemin-appât, marque rejouée ; ban dès le 1er contact (1 h → 24 h → 7 j) | — | **avance** |
| Intelligence par acteur | actord : acteurs ACT-NNNN, risque et confiance, 4 capteurs (WAF, authwatch, DPI, scan) ; échelle observe → tarpit → deny → quarantaine | décisions par IP | **avance** |
| Durée des bans | progressive pour leurres et campagnes ; **4 h fixe** pour regex et authwatch | durée par profil | **manque** : progressif partout |
| Décisions consommables | nftables local seulement | API locale + « bouncers » (pare-feu, proxy, serveur web) | **manque** : API de décisions |
| Partage | fédération signée de l'annuaire, **sans producteur** ; flux publics d'IOC en lecture | liste communautaire par API centrale | **manque** : producteur ; **avance** de principe : pas de serveur central |
| Listes d'autorisation | privé/boucle jamais bannis, box et Freebox protégées, robots vérifiés, coupe-circuits (20/h, 30/h) | listes d'autorisation | équivalent |
| Tableau de bord | panneaux séparés (menaces, acteurs, WAF, campagnes) | console unifiée | **manque** : vue unique |

**Mesures gk2 (24 h)** : `waf_ban` 2 422 entrées (≤1 h : 56, ≤24 h : 839, ≤7 j : 1 527) · raisons : leurres 958, mesure
actord 493, host_anomaly 246, lfi 217, scanners 91, xss 62, campagnes ~55, honeypot 53 · authwatch 68 bans (SMTP SASL)
· journal des menaces ~13 100 événements/j · 39 750 paquets rejetés par `waf_ban`.

---

## 🟣 DNS : ce qui est appris, ce qui est partagé

| Couche | gk2 |
|---|---|
| Listes compilées (webfilter, adblock, adulte) | 2,14 M zones chargées → **610 922 émises** (404 091 élaguées, 174 exceptions) |
| TV Privacy (TV suivies, 29 j) | **11,9 %** bloqué (319 119 requêtes, 610 domaines) ; 170 règles (114 confirmées : 75 admin, 39 auto) |
| Autolearn « #ads » | 8 000 traqueurs appris (plafond rond, à vérifier), 89 candidats |
| dns-guard (DGA, tunnel, exfiltration) | 2 751 alertes ; détecte, ne bloque pas lui-même |
| Flux publics d'IOC (ThreatMesh) | 241 843 entrées (IP et IOC, pas des domaines) |

**Partagé** : les indices TV seulement (38 de gk2 : 25 publicité, 11 pistage, 2 télémétrie + 1 légitime), sans appareil
ni date. **Non partagé** : règles auto, décisions, légitimes, classification, autolearn, alertes DGA, domaines des
leurres, bans du WAF. gk6 et gk7 n'apprennent rien (aucune TV suivie).

Garde-fous déjà en place (à reprendre partout) : catégories protégées (streaming, CDN, DRM, authentification, mises à
jour), pas d'écho, **un légitime freine**, **un pair ne fige rien** (un indice reçu n'ouvre qu'un essai), bornes de
volume, confiance minimale `LIMITED`, interrupteurs publier/recevoir.

---

## 🔵 Maillage : l'état réel

| Canal | État |
|---|---|
| Indices TV (MirrorNet → annuaire → pairs) | **fonctionne** (~17 min de bout en bout) ; gk2 → gk6 reçu (38), **appliqué : 0** ; gk7 ne reçoit pas gk2 (cause à établir) |
| Bans fédérés (`inet secubox_meshban banned`) | **vide** sur gk2, gk6, gk7 : aucun producteur automatique depuis le 26/08 (l'ancien pont est retiré) |
| ThreatMesh (pair à pair) | phase 2 jamais alimentée : aucune source `mesh:` ; seuls les flux publics |
| Exclusions MITM apprises | publiées signées, fichiers fédérés vides |

---

## Anomalies relevées

1. 🔒 `/etc/secubox/waf/` contient un vieux fichier de configuration du pont retiré avec un **mot de passe machine en clair**
   (service arrêté) : à retirer par le paquet, jamais à la main.
2. authwatch bannit dès le **1er** échec SASL sur un compte inexistant (signal « high ») : sans tolérance si la liste des
   comptes connus est incomplète ; la liste blanche est vide.
3. `secubox-dns-listes-contexte.timer` introuvable mais « en échec » sur gk2 (reste d'unité) — traité par le garde des
   minuteries (#3692).
4. Les campagnes arrivent « déjà banni » : étape à faible valeur ajoutée sur gk2.

---

## Évolution proposée

### waf-ng 2.0 — reprendre le meilleur, rester chez nous

1. **Scénarios déclaratifs** (`/etc/secubox/waf/scenarios.d/*.toml`) : seau percé (capacité, fuite, regroupement par
   IP/acteur/vhost), déclencheur, compteur ; évalués par sbxwaf et authwatch sur un **même schéma d'événements**
   (source, service, IP, compte, motif, gravité). Les règles publiques sous licence MIT peuvent inspirer ou être
   adaptées, mention de licence conservée ; aucun composant externe dans le chemin de décision.
2. **Décisions unifiées** : une seule table de décisions (IP ou acteur, portée, durée, origine, preuves) pour WAF,
   authwatch, leurres, actord et maillage ; **durée progressive partout** (récidive sur 30 j).
3. **API locale de décisions** (socket unix, lecture) : nftables reste le premier consommateur ; HAProxy, LXC, autres
   pare-feux peuvent lire la même vérité.
4. **Vue unique** : un panneau « Décisions » (qui, pourquoi, combien de temps, d'où) au lieu de quatre.

### ThreatMesh 2 — le maillage apprend ensemble

1. **Producteurs** : sbxwaf publie en `BanRecord` signé ce qui est **sûr** (leurres, campagnes, mesures actord ≥ 75/80,
   récidive) ; les regex isolées restent locales. ad-guard, dns-guard et autolearn publient leurs **apprentissages**
   (domaines, catégorie, confiance) par la même chaîne que les indices TV.
2. **Pondération** : une décision reçue pèse selon la confiance du pair, le nombre de box qui l'ont vue et sa fraîcheur ;
   seuil de déclenchement local ; vue « vu par N box ».
3. **Jamais imposé à l'aveugle** : un ban reçu est appliqué avec une durée courte et prolongé seulement si le pair le
   reconfirme ou si la box le voit elle-même ; un légitime local l'emporte ; jamais une IP de LAN, de maillage, de CDN
   protégé ou d'une box du parc.
4. **Vie privée** : rien d'appareil, de compte ni d'horaire ; des IP publiques d'attaquants et des domaines seulement.

### Étapes

| Étape | Contenu | Gain |
|---|---|---|
| 1 | producteur sbxwaf → bans fédérés (leurres, campagnes, actord) ; durée courte côté receveur | le maillage bloque enfin ce que gk2 voit |
| 2 | apprentissages DNS partagés (autolearn, DGA, légitimes) ; correctif gk7 ← gk2 | chaque box profite des autres |
| 3 | décisions unifiées + durée progressive partout + panneau Décisions | une seule vérité, lisible |
| 4 | scénarios déclaratifs et schéma d'événements | nouveaux services sans code |
| 5 | API locale de décisions | d'autres pare-feux s'alignent |

---

## Sources

- Mesures : relevés en lecture seule sur gk2, gk6, gk7 (2026-11-13) ; code `packages/secubox-toolbox-ng`,
  `packages/secubox-ad-guard`, `packages/secubox-annuaire`, `packages/secubox-mirrornet`.
- CrowdSec : [scénarios](https://docs.crowdsec.net/docs/v1.8/log_processor/scenarios/intro),
  [concepts](https://docs.crowdsec.net/docs/concepts), [moteur](https://doc.crowdsec.net/docs/intro) ; licence MIT du
  moteur ([pkg.go.dev](https://pkg.go.dev/github.com/crowdsecurity/crowdsec)) et des règles du Hub (à confirmer sur le
  fichier LICENSE du dépôt).
- Voir aussi : [[WAF-FR]] · [[Actor-Intelligence-FR]] · [[ThreatMesh-FR]] · [[DNS-Filtrage]]

---

*© 2026 CyberMind · Notre-Dame-du-Cruet, Savoie*
