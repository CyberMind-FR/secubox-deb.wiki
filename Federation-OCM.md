# Federation OCM — link two SecuBox Nextcloud instances

[Open Cloud Mesh](https://github.com/cs3org/OCM-API) lets two Nextcloud servers share files between users without either side hosting an account for the other. Useful when two SecuBox operators (yours + a friend's, or two devices of yours in different sites) want to share data through their existing accounts.

This page documents how to wire two SecuBox-DEB Nextcloud instances together.

Tracked in [#430](https://github.com/CyberMind-FR/secubox-deb/issues/430). Native UI integration in the dashboard is planned ; for now the workflow is `occ` CLI + the Nextcloud web settings.

---

## Concepts

- **Federated Cloud ID** : `user@cloud-host` — for example `gk2@cloud.gk2.secubox.in` or `admin@nc.amisecubox.in`. Acts as a routable address across OCM-compatible servers.
- **Trusted servers** : a list of other NC instances your server auto-accepts shares from. Without trust, every share requires manual accept.
- **OCM endpoint** : `/.well-known/ocm` on each server publishes the API surface ; servers discover each other through it.

---

## Prerequisites

Each NC must have the federation apps enabled (they're enabled by default in NC ≥ 30 ; check anyway).

```bash
# inside the LXC running NC
sudo -u www-data php /var/www/nextcloud/occ app:enable federation
sudo -u www-data php /var/www/nextcloud/occ app:enable federatedfilesharing
```

Each NC must be reachable on **port 443 (HTTPS)** from the other one. On SecuBox-DEB the chain `HAProxy → mitmproxy → nginx → NC LXC` already serves the OCM endpoints at `/.well-known/ocm`, `/ocm/shares`, `/ocm/notifications`. No nftables change is needed for outbound 443.

---

## Method A — ad-hoc share (no global trust)

Pick a folder in NC1 web UI → **Share** → type the federated ID `user2@nc2.example.com` → confirm. NC2's owner gets a notification in their NC and accepts. The shared folder appears in their `Files → Shared with me` as an external mount.

This is per-share. The two servers don't trust each other globally ; each share needs explicit accept on the receiving side.

---

## Method B — trusted servers (auto-accept)

Each NC adds the other to its trusted list. Once both directions are added, shares between users on the two servers are auto-accepted, and the share dialog auto-completes federated IDs.

### Via web UI

On each NC : `Settings → Administration → Sharing` → scroll to **Federated Cloud** → enter the other server's URL → **Add server**.

### Via CLI

```bash
# On NC1 — trust NC2
sudo -u www-data php /var/www/nextcloud/occ \
  federation:trusted-servers:add https://nc2.example.com

# On NC2 — trust NC1 (must be done on both sides)
sudo -u www-data php /var/www/nextcloud/occ \
  federation:trusted-servers:add https://cloud.gk2.secubox.in

# Verify
sudo -u www-data php /var/www/nextcloud/occ federation:trusted-servers:list
# Expected: a non-empty list with status "ok"
```

---

## Verifying the connection

```bash
# Check that NC2 exposes OCM
curl -sk https://nc2.example.com/.well-known/ocm | jq .
```

Expected output :

```json
{
  "enabled": true,
  "apiVersion": "1.0-proposal1",
  "endPoint": "https://nc2.example.com/ocm",
  "resourceTypes": [
    { "name": "file", "shareTypes": ["user", "group"],
      "protocols": { "webdav": "/public.php/webdav/" } }
  ]
}
```

If you get HTTP 404 or the `enabled: false` flag, the federation app isn't loaded on the target — go back to **Prerequisites**.

---

## Going further — WireGuard mesh between SecuBox devices

For two SecuBox devices that **you own** (not arbitrary public NCs), the recommended pattern is :

1. Establish a **WireGuard tunnel** between the two devices (via `secubox-wireguard` ; CSPN friendly, kernel native).
2. Add the *internal* mesh address to NC's `trusted_domains` on both sides.
3. Configure trusted-servers with the **mesh URL** rather than the public URL.

This way OCM traffic never traverses the public internet, mitmproxy/WAF doesn't have to inspect it, and you can run federation across NAT/firewalls without opening 443 to the world.

The dashboard integration (planned in #430) will expose this as a one-click "Pair with another SecuBox" workflow.

---

## Limits to know

- **No differential sync** — a file edited on both sides simultaneously results in a conflict, not a merge. (Same as Nextcloud's regular federated sharing.)
- **No cross-instance E2EE** — Nextcloud's end-to-end encryption keys are not shared between federated instances. For cryptographically strong cross-device sharing, use the WireGuard mesh pattern above + WebDAV mount (no OCM).
- **Share lifecycle tied to source** — if NC1 disables the federation app or deletes the share, the mounted folder disappears on NC2.
- **Display name vs federated ID** — the federated ID format is exact ; typos in the username won't auto-correct.

---

## Files & references

- Nextcloud docs : [Federated Cloud Sharing](https://docs.nextcloud.com/server/latest/admin_manual/configuration_files/federated_cloud_sharing.html)
- OCM spec : [cs3org/OCM-API](https://github.com/cs3org/OCM-API)
- Issue tracker : [#430](https://github.com/CyberMind-FR/secubox-deb/issues/430)
- Related : [[Cloud-Storage]] — Nextcloud package overview · [[WireGuard]] — mesh setup
