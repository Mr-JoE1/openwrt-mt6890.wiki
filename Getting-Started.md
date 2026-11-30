# Getting Started

This page is for someone reusing the target and packages: building an image for their own DWR-2000M A3, or
adapting the design to a similar MT6890 / T750 device. Read [[Architecture]] first.

## Prerequisites

* **An OpenWrt 24.10 tree.** The port was built and tested against **v24.10.8**: a full source checkout with feeds
  updated and installed (or an equivalent 24.10 SDK/buildroot that can build a full target). The test suites also
  need that tree to have built its host tools (`staging_dir/host/bin/jshn`, the staged netifd scripts, the uci
  source in `build_dir`).
* **A stock firmware dump from your own device:** the stock `/lib/modules/4.19.205` module tarball and a full stock
  rootfs (a tar of `/` over SSH, or `unsquashfs` of the stock rootfs UBI volume 0).
* **The four vendor packages, filled from that dump.** `vendor-kernel-4.19.205`, `vendor-modem-stack`,
  `vendor-mtwifi-fw` and `vendor-compat-libs` live under `package/vendor/` in your tree. **They are not published, by
  design**: they contain the proprietary modules, firmware and modem userspace, and each user imports them locally,
  sha256-pinned, from their own unit. The import tooling and the vendor recipes are not part of this release (see
  [[Modules-Scripts]] for the reasoning and [[Lessons]] §4 for the method).
* **A host with** POSIX `sh`, `bash` or `busybox ash`, `dash` (optional, preferred by the sysupgrade tests), `gcc`
  (to build a host `uci` for the migration tests), GNU coreutils, `hexdump`, `tar`, `gzip`.

## Consume this repository

Copy the target and the packages into the OpenWrt tree and build the device:

```sh
# from the root of this repository, with an OpenWrt v24.10.8 checkout in ./openwrt
cp -r target/linux/mt6890 openwrt/target/linux/
cp -r package/mt6890-*    openwrt/package/

# package/vendor/{vendor-kernel-4.19.205,vendor-modem-stack,vendor-mtwifi-fw,vendor-compat-libs}
# must already be populated from your own stock dump (not published)

cd openwrt
make menuconfig     # Target System: MediaTek MT6890 (T750)
                    # Subtarget:     Vendor 4.19 kernel
                    # Target Profile: D-Link DWR-2000M A3
make -j"$(nproc)"
```

Two notes:

* The generic `include/image.mk` still requires a kernel file for every device. Apply the one-line change that
  checks it only when the device sets `KERNEL` ([[Lessons]] §2).
* If `make defconfig` leaves any of `mt6890-mtkmipc`, `mt6890-mtkwifi` or `mt6890-sysupgrade` at `=m`, set it to `=y`
  in `.config` and re-run `make defconfig`; `=m` builds the package but does not put it in the rootfs.

Output in `bin/targets/mt6890/vk419/`:

| File | What |
|---|---|
| `openwrt-mt6890-vk419-dlink_dwr-2000m-a3-squashfs-factory-rootfs.bin` | 64 MiB `0xff`-padded UBI image: first install into the idle slot |
| `openwrt-mt6890-vk419-dlink_dwr-2000m-a3-squashfs-sysupgrade.tar` | `sysupgrade-<board>/{CONTROL,root,root.sha256}`, no kernel member |

Your sha256 will differ from the reference build (`065c67d7…`): it depends on timestamps and your stock inputs.
The image recipe is documented in [[Modules-Target-Vk419]].

## Run the test suites

Each package has a self-contained, host-side suite under `tests/`: no root, no network, no device, no vendor bytes
(the vendor tools are mocked). Point `OPENWRT_TOP` at the OpenWrt tree that built the host tools; if unset, each
suite assumes the package sits in `<tree>/package/<pkg>`.

```sh
export OPENWRT_TOP=$PWD/openwrt
sh package/mt6890-mtkmipc/tests/run.sh       # 51 cases
sh package/mt6890-mtkwifi/tests/run.sh       # 72 cases
sh package/mt6890-sysupgrade/tests/run.sh    # 120 cases
```

Each prints one `[PASS]`/`[FAIL]` line per case, then `RESULT: <n> passed, <m> failed`, and exits non-zero on any
failure. A suite exits 2 if a required host tool from the tree is missing.

| Suite | Needs from `$OPENWRT_TOP` | Shell override |
|---|---|---|
| mtkmipc | `staging_dir/host/share/libubox/jshn.sh`, `staging_dir/host/bin/jshn`, staged `lib/netifd/{netifd-proto.sh,utils.sh}` | `PROTO_SHELL` (default `busybox ash`, else `bash`; not `dash`, which can't source `jshn.sh`) |
| mtkwifi | host `jshn`, `package/network/config/wifi-scripts/files/lib/netifd/netifd-wireless.sh`, staged `lib/netifd/utils.sh` | `DRV_SHELL` (same defaults) |
| sysupgrade | `build_dir/target-*/uci-*/` + `staging_dir/host/lib/libubox.a` to compile a host `uci` (or set `MT6890_TEST_UCI=/path/to/uci`); optionally a built `factory-rootfs.bin` (otherwise `[SKIP]`) | `TEST_SHELL` (default `dash`, else `sh`) |

Examples:

```sh
PROTO_SHELL=bash sh package/mt6890-mtkmipc/tests/run.sh
TEST_SHELL=bash  sh package/mt6890-sysupgrade/tests/run.sh
MT6890_TEST_UCI=/usr/bin/uci sh package/mt6890-sysupgrade/tests/run.sh
```

What each suite covers: [[Modules-Mtkmipc]], [[Modules-Mtkwifi]], [[Modules-Sysupgrade]].

The build guard can be run on any staged rootfs:

```sh
bash scripts/ab_guard.sh <rootfs-dir | rootfs.tar[.gz|.xz|.zst]>   # 0 clean, 1 refused, 2 usage/input error
```

## Flashing

**Connecting to the stock unit** (facts from the reference DWR-2000M A3):

* The stock SSH login is **`admin`** (uid 0, full root), not `root`.
* Stock dropbear offers only an `ssh-rsa` host key; OpenSSH ≥ 8.8 refuses it ("no matching host key type found").
  Add to `~/.ssh/config`: `Host dwr` / `HostName <router-ip>` / `User admin` / `HostKeyAlgorithms +ssh-rsa` / `PubkeyAcceptedAlgorithms +ssh-rsa`.
* Make the partition dumps from Linux or WSL (`ssh dwr "nanddump -q /dev/mtdN" > file`), never through PowerShell redirects — they are binary.


Flashing a unit: [[Installing]] (one-liner or manual, both built on `scripts/dwr2000m-flash.sh`), then
[[Validating]] on the result. The first install writes only the idle `rootfs_X` slot and the `misc` boot record, with
read-back gates at every step. Later upgrades between releases use plain `sysupgrade` (see [[Modules-Sysupgrade]]).
