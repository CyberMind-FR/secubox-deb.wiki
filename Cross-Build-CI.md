# Cross-Build CI — the v2.13.x arm64 journey

The arm64 publish path was broken between **v2.13.0 (2026-05-29)** and **v2.13.4 (2026-05-31)** — five releases, three back-to-back PRs, each correct on its own and each only revealing the next failure mode.

This page documents the chain so the next operator hitting a similar dual-arch CI issue doesn't have to re-discover the same three traps.

---

## The setup

- GitHub Actions runner : `ubuntu-22.04` (amd64).
- Build target : `bookworm` arm64 + amd64.
- Build tool : `dpkg-buildpackage` invoked by `.github/workflows/build-packages.yml`.
- Constraint : cross-compile arm64 packages on the amd64 runner — no native arm64 runners (cost).

The matrix expands across `(package, arch)` so each Architecture-specific package gets two build jobs (`amd64` + `arm64`) and Architecture-`all` packages get a single `amd64` job (`arm64` jobs are skipped via an early `if`).

---

## Trap 1 — `dh_shlibdeps` on prebuilt arm64 ELF ([#425](https://github.com/CyberMind-FR/secubox-deb/issues/425) → [PR #426](https://github.com/CyberMind-FR/secubox-deb/pull/426))

`secubox-sentinelle-gsm` ships a prebuilt arm64 binary (`bin/secubox-redsea`, FM-RDS decoder). On the amd64 runner, `dh_shlibdeps` :

```
dpkg-shlibdeps: error: cannot find library libliquid.so.1 needed by debian/secubox-sentinelle-gsm/usr/libexec/secubox/secubox-redsea
```

`dh_shlibdeps` is trying to walk the prebuilt binary's runtime dependencies, but `libliquid.so.1` is the arm64 ABI and isn't on the amd64 runner.

**Fix** : override `dh_shlibdeps` in `debian/rules` to skip the prebuilt binary :

```makefile
override_dh_shlibdeps:
	dh_shlibdeps -Xsecubox-redsea
```

The runtime deps are already declared explicitly in `debian/control`, so skipping the auto-scan is safe.

---

## Trap 2 — `dpkg-buildpackage` produces amd64 .debs on arm64 matrix entries ([#427](https://github.com/CyberMind-FR/secubox-deb/issues/427) → [PR #428](https://github.com/CyberMind-FR/secubox-deb/pull/428))

After #425, the `secubox-sentinelle-gsm arm64` build *succeeds*. But `build-packages / publish` then fails with :

```
dpkg-genbuildinfo: error: binary build with no binary artifacts found
```

Root cause : without an explicit architecture flag, `dpkg-buildpackage` defaults to the **runner's** architecture (amd64). So even on the `arm64` matrix entry, the build produces an `amd64` .deb (or skips because the package is arm64-only), and `publish` finds no arm64 artifacts.

**Fix** : pass `-a ${{ matrix.arch }}` to `dpkg-buildpackage` :

```yaml
- name: Build ${{ matrix.package }} (${{ matrix.arch }})
  run: |
    cd packages/${{ matrix.package }}
    dpkg-buildpackage -us -uc -b -a ${{ matrix.arch }}
```

Now `dpkg-buildpackage -a arm64` correctly targets arm64 and produces `*_arm64.deb`.

---

## Trap 3 — debhelper invokes missing cross-toolchain binaries ([#431](https://github.com/CyberMind-FR/secubox-deb/issues/431) → [PR #432](https://github.com/CyberMind-FR/secubox-deb/pull/432))

After #427, builds *try* to produce arm64 binaries. New failure :

```
secubox-sentinelle-gsm arm64 — dh_strip: aarch64-linux-gnu-strip: No such file or directory
secubox-daemon arm64        — dh_makeshlibs: aarch64-linux-gnu-objdump: No such file or directory
```

When `dpkg-buildpackage -a arm64` runs on an amd64 host, debhelper resolves binutils by triplet : `aarch64-linux-gnu-strip` instead of plain `strip`. The runner's default toolchain only has the amd64 versions.

**Fix** : install the arm64 cross-binutils when the matrix entry is arm64, folded into the existing apt step :

```yaml
- name: Install build dependencies
  run: |
    sudo apt-get install -y -qq \
      build-essential dpkg-dev debhelper devscripts fakeroot \
      dh-python python3-all python3-setuptools
    # arm64 cross-toolchain — dh_strip and dh_makeshlibs invoke
    # aarch64-linux-gnu-{strip,objdump} when -a arm64 is passed (#431).
    if [ "${{ matrix.arch }}" = "arm64" ]; then
      sudo apt-get install -y -qq --no-install-recommends \
        binutils-aarch64-linux-gnu
    fi
```

~5 MB extra, ~3 s setup overhead. The whole arm64 fleet now builds in one shot.

---

## Why didn't this just fail loud the first time ?

Each step has a fallback path that *looks* like success :

- `dpkg-buildpackage` without `-a` happily produces *some* artifact (just on the wrong arch) — exit 0.
- debhelper's `|| warn` patterns swallow individual tool failures and continue — exit 0 from the script.
- `apt-get install` failing mid-script in a chroot still allows the surrounding script to proceed.
- The final `publish` step is the only one with a strict invariant ("every arch must have at least one .deb"), and by then the diagnostic context is two stages back.

The lesson : **make the matrix entry fail at the earliest step** where the wrong outcome occurs. v2.13.4 ships the chain ; v2.13.5 should add an assertion right before `publish` that the per-arch artefact set is non-empty.

---

## Verifying the chain

After a release tag, check :

```bash
# arm64 packages indexed in APT
curl -s https://apt.secubox.in/dists/bookworm/main/binary-arm64/Packages | grep -c '^Package:'
# expect : 15 (as of v2.13.4)

# arm64 assets in the GH release
gh release view v2.13.4 --json assets --jq '.assets[] | select(.name | endswith("_arm64.deb")) | .name'
# expect : 5 (secubox-daemon, secubox-daemon-c3box, secubox-sentinelle-gsm, secubox-redroid, + SHA256SUMS)

# build-packages run conclusion
gh run list --workflow "Build SecuBox .deb packages" --branch v2.13.4 --json conclusion
# expect : success
```

---

## Kiosk image chain — the v2.13.5 → v2.13.10 saga (#436)

A separate cross-build chain, **not** for packages — for the rpi400
**image build** in `build-rpi-usb.sh`. Where the packages chain
(traps 1-3 above) was about cross-compiling .debs on the amd64 runner,
this chain is about running a foreign-arch debootstrap chroot via
qemu-aarch64-static.

After v2.13.4 shipped clean packages, **#433** revealed that the
rpi400 image build was *silently* shipping without the kiosk : the
script printed `[OK] Kiosk mode installed and enabled` while the
final .img had no chromium, no kiosk service, no boot-mode seed.

PR #435 (v2.13.5) made the kiosk install **fail-loud** and added a
build-time assertion right before Step 7's rsync. That assertion
then exposed FIVE stacked qemu-arm64 chroot bugs over six tags :

| Tag | PR | Failure exposed | Fix |
|-----|-----|-----------------|-----|
| v2.13.5 | #435 | `[OK]` was lying | fail-loud + pre-rsync assertion |
| v2.13.6 | #437 | `Failed to connect to bus: Host is down` cascading through every secubox-* postinst | systemctl wrapper exports `SYSTEMD_OFFLINE=1` ; `policy-rc.d` 101 blocks invoke-rc.d ; tmpfs at `/boot/firmware` (64M) |
| v2.13.7 | #438 | ENOSPC on tmpfs + `findmnt: can't read /proc/mounts` | tmpfs 64M → 512M + bind `/proc`,`/sys` into chroot |
| v2.13.8 | #439 | `secubox-kiosk.service not in graphical.target.wants/` | explicit `ln -sf` of the WantedBy symlink |
| v2.13.9 | #440 | assertion still failed — absolute symlink target unreadable from host | switch to relative target (`../secubox-kiosk.service`) |
| **v2.13.10** | **#441** | Step 7 : `config.txt: No such file` — tmpfs at `/boot/firmware` discarded raspi-firmware's writes on umount | tmpfs → `mount --bind ${ROOTFS}/boot/firmware ${ROOTFS}/boot/firmware` (self-bind preserves writes) |

### What this taught about debootstrap+qemu chroots

* `/run/systemd/system` bind-mounted from host makes systemctl believe
  systemd is running. **Fix** : wrap systemctl with one that exports
  `SYSTEMD_OFFLINE=1` before exec'ing the real binary. systemctl then
  enables/disables units via filesystem only.
* `policy-rc.d` returning 101 is the other half — blocks invoke-rc.d
  from trying to *start* daemons during apt operations.
* For mountpoints needed by build-time hooks (raspi-firmware's
  `mountpoint -q /boot/firmware`), use **bind-mount on self**, never
  tmpfs. tmpfs throws away postinst writes ; self-bind preserves them
  in the underlying directory.
* `[[ -e symlink ]]` from the host follows the symlink target. Absolute
  symlinks inside `${ROOTFS}` point to non-existent host paths. Use
  relative targets (matches systemctl's own convention anyway).

### How to verify v2.13.10's rpi400 image

```bash
# Find the build-live-usb run for the tag
RUN=$(gh run list --workflow "Build SecuBox Live USB (All Platforms)" \
                  --branch v2.13.10 --limit 1 --json databaseId \
                  --jq '.[0].databaseId')

# Confirm rpi400 job succeeded
gh run view "$RUN" --json jobs --jq \
  '.jobs[] | select(.name | contains("rpi400")) | "\(.conclusion)"'
# expect : success

# Download the workflow artifact (the Release publish may have failed
# due to orthogonal x64/mochabin/espressobin failures, but the artifact
# is published from the rpi400 job itself)
gh run download "$RUN" -n secubox-rpi-arm64-bookworm -D /tmp/rpi
ls /tmp/rpi  # expect : .img.gz + .sha256

# Flash + boot Pi 400
sudo bash -c "gunzip -c /tmp/rpi/secubox-rpi-arm64-bookworm.img.gz | \
              dd of=/dev/mmcblk0 bs=4M conv=fsync status=progress"
```

---

## See also

- [[Architecture]] — package structure (which packages are arch-specific vs all)
- [[Kiosk-Mode]] — what the kiosk image actually does at runtime
- v2.13.4 release notes (packages chain) : https://github.com/CyberMind-FR/secubox-deb/releases/tag/v2.13.4
- v2.13.10 was not auto-released (image artefact only, see above)
