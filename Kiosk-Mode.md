# Kiosk Mode

The kiosk mode boots a SecuBox device directly into a fullscreen Chromium window pointed at `http://127.0.0.1/`. It's intended for **reception / lobby / lab** terminals where the device is the entire UI.

Available on: `rpi400` (Pi 400 keyboard + HDMI form factor), `live-amd64` (validated in VBox/QEMU).

---

## Boot flow

```
firmware → kernel → systemd → default.target (graphical.target)
                  → autologin tty1
                  → /var/lib/secubox/boot-mode read (= "kiosk")
                  → secubox-kiosk.service starts on vt7
                  → startx -- :0 vt7 -nocursor
                  → ~/.xinitrc → openbox → /usr/share/secubox/kiosk/secubox-kiosk.sh
                  → chromium --kiosk --noerrdialogs --disable-translate http://127.0.0.1/
```

The first thing the operator sees is the SecuBox login screen rendered by the `secubox-hub` web UI — username + password + Sign In, no shell, no console, no taskbar.

---

## How to enable

### Pi 400 image (rpi400)

The image is built kiosk-on by the CI matrix entry :

```yaml
- platform: rpi400
  arch: arm64
  script: build-rpi-usb.sh
  extra_args: "--kiosk"
```

`--kiosk` triggers `INCLUDE_KIOSK=1` in `image/build-rpi-usb.sh`, which :

1. `apt-get install xserver-xorg xinit openbox chromium x11-xserver-utils`
2. copies `image/kiosk/secubox-kiosk.sh` + `xinitrc` to the rootfs
3. writes `/etc/systemd/system/secubox-kiosk.service` (vt7 startx unit)
4. seeds `/var/lib/secubox/boot-mode = "kiosk"`
5. `systemctl set-default graphical.target` + `enable secubox-kiosk.service`

### Manual enable on a normal install

```bash
sudo apt install xserver-xorg xinit openbox chromium x11-xserver-utils
sudo cp /opt/secubox-image-kiosk/{secubox-kiosk.sh,xinitrc} /usr/share/secubox/kiosk/
sudo cp /opt/secubox-image-kiosk/secubox-kiosk.service /etc/systemd/system/
echo kiosk | sudo tee /var/lib/secubox/boot-mode
sudo systemctl set-default graphical.target
sudo systemctl enable secubox-kiosk.service
sudo reboot
```

### Boot menu (early-boot mode switcher)

The image ships `/usr/local/bin/secubox-bootmenu`. Hold any key during the 5-second prompt and choose : `1=normal · 2=kiosk · 3=console · 4=bridge · 5=minimal`. Selection persists in `/var/lib/secubox/boot-mode`.

---

## Known issues

- **[#433](https://github.com/CyberMind-FR/secubox-deb/issues/433)** — *Closed by PR #435 (2026-05-31)*. The script was reporting `[OK] Kiosk mode installed and enabled` while the image was missing every kiosk artefact. Fixed by removing the `|| warn` swallow on apt errors and adding a build-time assertion right before Step 7's rsync that verifies every artefact (chromium, startx, openbox, secubox-kiosk.sh, .xinitrc, secubox-kiosk.service, boot-mode = "kiosk", default.target → graphical.target, graphical.target.wants symlink). Any missing artefact aborts the build.
- **[#436](https://github.com/CyberMind-FR/secubox-deb/issues/436)** — *Closed by PRs #437/#438/#439/#440/#441 (2026-06-01)*. After #433 made the assertion fail-loud, the build then revealed five stacked qemu-arm64 chroot bugs ; v2.13.10 is the first rpi400 image where `--kiosk` actually produces a working kiosk-by-default image. See [[Cross-Build-CI#kiosk-image-chain]] for the five-step debugging journey.
- **[#434](https://github.com/CyberMind-FR/secubox-deb/issues/434)** — Login lockdown after N failed attempts is **not yet implemented**. The login form shows `Invalid credentials` inline but stays open for unlimited retries. The roadmap is a full-context lockdown (entire VM on VBox deployments, fullscreen overlay + disabled sysrq/tty switches on bare metal), unlock via reboot / USB key / timed.

---

## Hardening notes

- AppArmor profile for `secubox-kiosk.service` (enforce mode) — restricts chromium to `http://127.0.0.1/` and bind-mounts only what the UI needs.
- `getty@tty1` autologin is the **only** auto-login surface ; tty2..6 require user creds.
- The kiosk binds the local socket only ; the public-facing UI goes through HAProxy + mitmproxy + nginx like any other SecuBox vhost.
- For CSPN deployments, pair with `secubox-auth` rate-limiting (in progress, see #434) and `secubox-audit` immuable event log.

---

## Files

| Path | Purpose |
|------|---------|
| `image/build-rpi-usb.sh` | Build script entry point with `--kiosk` flag |
| `image/kiosk/secubox-kiosk.sh` | Chromium launcher with `--kiosk --noerrdialogs` |
| `image/kiosk/xinitrc` | X session — `exec openbox-session` + autostart |
| `/etc/systemd/system/secubox-kiosk.service` | systemd unit, runs `startx` on vt7 |
| `/var/lib/secubox/boot-mode` | Mode flag read by `secubox-bootmenu` |
| `/usr/share/secubox/kiosk/` | Installed launcher scripts |

---

## See also

- [[Live-USB-VirtualBox]] — testing the live amd64 image in VBox
- [[Cross-Build-CI]] — how the build chain ensures arm64 .debs land
- [[Architecture]] — module hierarchy (the kiosk is L1 / AUTH layer)
