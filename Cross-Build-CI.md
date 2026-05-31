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

## See also

- [[Architecture]] — package structure (which packages are arch-specific vs all)
- [[Kiosk-Mode]] — `--kiosk` flag CI propagation (separate matrix trap)
- v2.13.4 release notes : https://github.com/CyberMind-FR/secubox-deb/releases/tag/v2.13.4
