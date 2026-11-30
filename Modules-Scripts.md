# Module: `scripts/`

Published scripts, by role:

| Script | Role |
|---|---|
| `ab_guard.sh` | build-time guard against the stock slot-cloning logic (this page) |
| `verify-image.py` | offline audit of a built image before it is tagged: UBI geometry, volume table, squashfs contents, vendor-binary hashes, stamp, forbidden files |
| `kmod-provides.py` | derives the `kmod-*` PROVIDES of `vendor-kernel-4.19.205` from the device kernel config and shipped modules; `--explain <kmod>` |
| `publish-feed.py` | builds, signs and uploads the release's core opkg feed; excludes `vendor-*` and asserts the asset list |
| `device-validate.sh` | the on-device release gate, 102 checks ([[Validating]]) |
| `dwr2000m-flash.sh` | the on-device first-install flasher: phases, dump gate, sha-gated fetch, write + read-back, boot record ([[Installing]]) |
| `install.sh` | the PC-side one-line installer wrapping the above ([[Installing]]) |
| `import-stock.sh` | populates `package/vendor/*/files` from your own stock dump (never published content) |

Each has a host test under `scripts/tests/`.

## `ab_guard.sh`

A build-time guard that **refuses a staged
rootfs containing the stock A/B "sync" logic**.

## What it guards against

On the stock firmware, the boot-done init script `/etc/init.d/zmtk_boot_done` calls `ab_image_sync`
(`zmtk_boot_done:42,81`). That routine **clones the running slot over the other slot**. In this port the other
slot is the fallback: either the untouched stock slot during the first install, or the previous 24.10 slot after an
upgrade. If any of that logic survived into the 24.10 rootfs, a single boot could overwrite the fallback slot, or a
half-booting image could overwrite a good one ([[Porting-Analysis]] §7.5, risk R1 in §9; design rule in the
development analysis §6.5: never ship the stock `lib/upgrade/{bootctrl.sh,platform.sh}` or `zmtk_boot_done`).

The port therefore imports **no** stock init or upgrade scripts. Its own good-boot marker, `mt6890-bootok`, only clears
the running slot's tries byte ([[Modules-Sysupgrade]]). `ab_guard.sh` enforces this mechanically on the built tree.

## What it checks

Forbidden tokens: `ab_image_sync`, `zmtk_boot_done`.

* **File contents:** `grep -r -l -a -E` over the whole tree, binary-safe, symlinks not followed. Each hit prints
  `FORBIDDEN content [<tokens>]: /<path>`.
* **File and symlink names:** `find` for `*ab_image_sync*` / `*zmtk_boot_done*`. Each hit prints
  `FORBIDDEN name: /<path>`.

It is strict on purpose: during development it flagged a *comment* in the port's own scripts that named the stock
script. The comment was reworded ("stock boot-done init script"); the guard was not relaxed ([[Lessons]] §8).

## Usage

```
ab_guard.sh [-q] <rootfs-dir | rootfs.tar[.gz|.xz|.zst]>
```

| Argument / option | Meaning |
|---|---|
| `<rootfs-dir>` | a staged rootfs directory, scanned in place |
| `<rootfs.tar…>` | a tarball, extracted to a temporary directory (removed on exit). `.tar.zst`/`.tzst` via `zstd -dc`; other compressions are auto-detected by `tar` (gz/xz/bz2) |
| `-q`, `--quiet` | print only the offending paths |
| `-h`, `--help` | usage |
| `--` | end of options |

Examples:

```sh
bash scripts/ab_guard.sh build/staged-rootfs/
bash scripts/ab_guard.sh -q rootfs.tar.xz
```

Without `-q`, a clean run prints `ab_guard: OK - no ab_image_sync zmtk_boot_done in <target>` and a refused run
prints `ab_guard: REFUSED - stock A/B sync logic present in <target>` on stderr.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | clean: no forbidden token in any content or name |
| `1` | forbidden token found (content or name) |
| `2` | usage or input error: no/extra argument, unknown option, path does not exist, tarball cannot be extracted |

Requirements: `bash` (arrays, `pipefail`, process substitution), GNU `grep`/`find`/`tar`, `mktemp`, and `zstd` for
`.zst` input.
