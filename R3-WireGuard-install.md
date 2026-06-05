# R3 WireGuard — Install all-OS guide

The **R3 mode** of SecuBox ToolBoX (VILLAGE3B cabine) lets you carry the
mitm transparency layer with you on any network (mobile data, public WiFi,
home WiFi) via a WireGuard tunnel back to the cabine.

This guide covers **CA cert install for every major OS**.

---

## Architecture overview

```
[Device] —UDP 51820 WireGuard tunnel→ [Cabine 10.99.1.1]
                                        │
                                        └─ nft DNAT tcp 443/80
                                           ↓
                                        [mitm-wg 10.99.1.1:8081]
                                           │
                                           └─ HTTPS decrypt + banner
                                             (whitelist: Signal, banks, …
                                              passes through)
```

- WG peer subnet `10.99.1.0/24`, peer IP assigned per device
- mitm decrypts using **Gondwana ToolBoX R3 CA** (separate from R1/R2 captive)
- Whitelist bypass for Signal, WhatsApp, Telegram, Apple Push/iCloud, banks
  (full list at `/admin/filter-control` on the cabine)

---

## Step 1 — Install WireGuard client

| OS | Download | Notes |
|----|----------|-------|
| **iOS / iPadOS** | [App Store](https://apps.apple.com/app/wireguard/id1441195209) | free |
| **Android** | [Play Store](https://play.google.com/store/apps/details?id=com.wireguard.android) · [F-Droid](https://f-droid.org/packages/com.wireguard.android/) | free |
| **macOS** | [App Store](https://apps.apple.com/app/wireguard/id1451685025) · or `brew install wireguard-tools` | free |
| **Windows** | [wireguard.com/install](https://www.wireguard.com/install/) | installer .msi |
| **Linux** | `apt install wireguard` · `dnf install wireguard-tools` · `pacman -S wireguard-tools` | kernel module + CLI |

---

## Step 2 — Get the WG profile

Go to `https://kbin.gk2.secubox.in/wg/r3-install` from the device.

- **Mobile** : scan the QR with the WireGuard app's "Add tunnel from QR"
- **Desktop / CLI** : download the `.conf` file from `/wg/profile/new`

The profile contains a **freshly generated unique keypair** for your device
and assigns you a stable IP in `10.99.1.0/24`. It's tied to that device —
don't share it.

---

## Step 3 — Install the R3 CA certificate

This is the trickiest part. The CA is **separate** from the R1/R2 captive CA
because mitm-wg runs on a different network namespace with its own root.

CA details :

```
Subject : C=FR, ST=Auvergne-Rhone-Alpes, L=Notre-Dame-du-Cruet,
          O=CyberMind Gondwana, OU=ToolBoX R3 WireGuard,
          CN=Gondwana ToolBoX R3 CA
Valid   : 10 years
```

Download links :
- `/wg/ca.pem` — PEM (Linux / Windows / macOS / Android)
- `/wg/ca.mobileconfig` — Apple aspen config (iOS/macOS one-tap)

### 🍎 iOS / iPadOS

1. Safari → `https://kbin.gk2.secubox.in/wg/ca.mobileconfig`
2. **Allow** download → open in **Settings**
3. Settings → General → **VPN & Device Management** → install profile
4. Settings → General → About → **Certificate Trust Settings**
5. Toggle ON **« Gondwana ToolBoX R3 CA »** 🟢

### 🤖 Android (11+)

> ⚠ **Chrome cannot install a CA directly anymore** (Android 11+ security policy).
> You **must** go through Settings.

1. Download `/wg/ca.pem` (saved to Downloads folder)
2. Open **System Settings** (not Chrome)
3. → **Security & privacy** (or "Security")
4. → **Encryption & credentials** (or "Credentials")
5. → **Install a certificate** → **CA certificate**
6. Accept the security warning
7. Select `ca.pem` from Downloads
8. Confirm PIN/biometric if asked

**Verify** :
```
Settings → Security → Trusted credentials → USER tab
→ « Gondwana ToolBoX R3 CA » must be listed ✓
```

### 🐧 Linux

**Debian / Ubuntu :**
```bash
wget https://kbin.gk2.secubox.in/wg/ca.pem -O gondwana-toolbox-r3.crt
sudo mv gondwana-toolbox-r3.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

**Fedora / RHEL / Rocky :**
```bash
wget https://kbin.gk2.secubox.in/wg/ca.pem -O gondwana-toolbox-r3.crt
sudo mv gondwana-toolbox-r3.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```

**Arch :**
```bash
wget https://kbin.gk2.secubox.in/wg/ca.pem
sudo trust anchor --store ca.pem
```

**Firefox** (uses its own NSS store) :
- Preferences → Privacy & Security → Certificates → View Certificates
- Authorities tab → Import → select `ca.pem` → trust for websites

**Chrome / Chromium** (per-user NSS) :
```bash
certutil -d sql:$HOME/.pki/nssdb -A -t "C,," \
    -n "Gondwana ToolBoX R3 CA" -i ca.pem
```

**Quick CLI tunnel up/down :**
```bash
wget https://kbin.gk2.secubox.in/wg/profile/new -O village3b.conf
sudo wg-quick up ./village3b.conf
# stop
sudo wg-quick down ./village3b.conf
```

### 💻 macOS

**GUI :**
1. Double-click `ca.pem` → opens in **Keychain Access**
2. Choose keychain **System** (not Login)
3. Authenticate with your macOS password
4. Double-click the installed cert → **Trust** → "Always Trust"

**CLI :**
```bash
sudo security add-trusted-cert -d -r trustRoot \
    -k /Library/Keychains/System.keychain ca.pem
```

### 🪟 Windows

**PowerShell (Administrator) :**
```powershell
Import-Certificate -FilePath .\ca.pem `
    -CertStoreLocation Cert:\LocalMachine\Root
```

**GUI :**
1. Double-click `ca.pem` → **Install Certificate**
2. Store Location : **Local Machine** (not Current User)
3. Certificate store : **Trusted Root Certification Authorities**

---

## Step 4 — Activate the tunnel

1. Open WireGuard app
2. Toggle ON the `village3b-toolbox` profile
3. The VPN icon appears in the status bar
4. Browse to any HTTPS site → the **ToolBoX R3 banner** appears at the top
5. Tap **Mon rapport** in the banner → see your live session report

---

## Step 5 — Verify

Go to `https://kbin.gk2.secubox.in/landing` → click **🔬 Tester** in the
"Vérifier mon certificat R3" card. If you see :

- 🟢 — CA installed correctly, mitm is decrypting
- 🔴 — CA not installed or tunnel down

---

## Apps that DON'T go through mitm (whitelist)

By design, certain apps are **always bypassed** (TLS passthrough, no decrypt).
This is required for cert-pinning apps and E2E protocols :

- **Signal** — pinned cert + E2E
- **WhatsApp** — cert pinning
- **Telegram** — pinned + custom protocols
- **Apple Push / iMessage / FaceTime** — pinned
- **iCloud / iCloud Drive** — pinned
- **French banks** : BNP, Crédit Mutuel, Crédit Agricole, BPCE, SG

See live list at `https://kbin.gk2.secubox.in/admin/filter-control`.

---

## Troubleshooting

### Banner doesn't appear

- Check WG tunnel is actually ON (status bar VPN icon)
- Check CA is installed AND trusted (iPhone : Settings → About → Trust Settings)
- Check the page is `text/html` and HTTP 200 (banner skips JSON, images, etc.)
- Some sites have ultra-strict CSP — banner falls back to CSP-strict variant

### HTTPS fails on all sites once WG is ON

- CA not installed → install it (step 3)
- CA installed but **not trusted** (iPhone) → enable in Trust Settings

### Tunnel won't connect

- Check `https://kbin.gk2.secubox.in/wg/status` shows your peer's `latest handshake`
- Firewall blocking UDP 51820 (rare on mobile)
- DSL port-forwarding broken on the cabine side (ask admin)

---

## See also

- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Privacy & data retention](Privacy)

🌐 SecuBox-Deb · CyberMind / Gérald Kerma · Notre-Dame-du-Cruet, Savoie ·
[cybermind.fr](https://cybermind.fr)
