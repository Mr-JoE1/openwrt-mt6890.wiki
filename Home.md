# OpenWrt 24.10 for D-Link DWR-2000M A3 (MediaTek MT6890)

![](https://github.com/Mr-JoE1/openwrt-mt6890/raw/main/docs/images/dwr-2000m-a3.png)

The D-Link DWR-2000M hardware revision A3 is a 5G CPE built on the MediaTek MT6890 (Dimensity T750) SoC. Its vendor
firmware is OpenWrt 19.07 on a heavily patched Linux 4.19.205 kernel. This project replaces only the **userspace**
with **OpenWrt 24.10.8**. It is built as a regular source target (`target/linux/mt6890`, subtarget `vk419`) whose
kernel step is a **no-op**, so the **stock 4.19.205 kernel**, the bootloaders and the modem firmware stay exactly as
shipped. The output is a single **rootfs-only 64 MiB UBI image** that goes into the inactive A/B slot. Cellular data,
Wi-Fi and A/B sysupgrade are implemented as small netifd and sysupgrade shell packages driving the stock vendor tools.

## Status

| | |
|---|---|
| Final factory image | sha256 `065c67d7…` (64 MiB UBI, `squashfs-factory-rootfs.bin`) |
| Kernel modules in the image | **136/136** stock `.ko` hash-verified |
| `mt6890-sysupgrade` tests | **120/120** mocked cases (89 A/B + migration, 31 bootok) |
| `mt6890-mtkmipc` / `mt6890-mtkwifi` tests | 51/51 · 72/72 mocked cases (243 total) |
| On-device flash | **Pending.** Nothing has been flashed to hardware yet; see [[Flash-Plan]] |

## Key Concepts

* **No-op kernel design.** The vendor modules import symbols that exist only in the vendor vmlinux, and
  `MODVERSIONS=y` CRC-checks each one, so the kernel can't be rebuilt from OpenWrt sources. The target declares
  `KERNEL_PATCHVER:=6.6` only so the 24.10 toolchain and `linux-headers` build. `Kernel/CompileModules` and
  `Kernel/CompileImage` are overridden to create empty placeholders, and no 6.6 kernel is compiled or shipped.
* **Rootfs-only 64 MiB UBI.** The device recipe sets `KERNEL :=` empty. The image is a UBI container with two
  dynamic volumes: `rootfs` (squashfs-xz) and `rootfs_data` (UBIFS overlay, formatted on first boot). Its geometry
  matches the stock slot: PEB 256 KiB, VID header at 4096, LEB 253,952 B, 256 PEB.
* **A/B slots with fallback.** `rootfs_a` (mtd29) and `rootfs_b` (mtd42) are selected by a 16-byte boot record in
  `misc` (4 copies). An upgrade writes the inactive slot, verifies it and switches the record **last**. The new slot
  gets `tries = 03`. If it doesn't boot, the preloader falls back to the other slot. `mt6890-bootok` clears the running
  slot's tries after a good boot.
* **136 prebuilt vendor `.ko` bundle.** A local-only `vendor-kernel-4.19.205` package installs the stock modules with
  `Provides: kernel (=4.19.205)` and `kmod-*` stubs for the built-ins, so 24.10 package dependencies resolve. Vendor
  binaries are **not** published; each user imports them from their own device dump.
* **netifd proto/wireless plugins.** Cellular is a netifd protocol handler (`proto mtkmipc`) over the stock
  `mipc_wan_cli`. Wi-Fi is a netifd wireless handler (`mtwifi`) that renders UCI into the stock `.dat` profiles and
  drives the stock `/sbin/wifi`.

## Module Map

| Page | Covers |
|---|---|
| [[Architecture]] | System shape, build chain, runtime boot, A/B slot state machine, key design decisions |
| [[Getting-Started]] | Prerequisites, consuming the tree in an OpenWrt checkout, running the test suites |
| [[Modules-Target-Vk419]] | `target/linux/mt6890/`: target Makefile, `vk419`, image recipe, `config-6.6`, base-files |
| [[Modules-Mtkmipc]] | `package/mt6890-mtkmipc`: the cellular netifd proto, options, data-call protocol, tests |
| [[Modules-Mtkwifi]] | `package/mt6890-mtkwifi`: the `mtwifi` wireless handler, default config, LuCI shim, tests |
| [[Modules-Sysupgrade]] | `package/mt6890-sysupgrade`: `platform.sh`, `mt6890-bootctl`, `mt6890-bootok`, UCI migration, tests |
| [[Modules-Scripts]] | `scripts/ab_guard.sh`: the build guard against the stock slot-cloning logic |
| [[Diagrams-Sequences]] | Sequence diagrams: data-call bring-up, A/B sysupgrade with fallback, bootok, first-boot migration |
| [[Porting-Analysis]] | The full reverse-engineering analysis: kernel, modules, DTB, A/B record, MIPC, risks |
| [[Flash-Plan]] | Step-by-step first install into the idle slot, with read-back gates and rollback |
| [[Lessons]] | What the port taught, in the order it happened |

## Start here

* New to the project: [[Architecture]], then [[Getting-Started]].
* Background and evidence: [[Porting-Analysis]].
* Before touching a device: [[Flash-Plan]].
* Methodology and pitfalls: [[Lessons]].

## Author

Maher. Released under the MIT license; vendor binaries keep their original licenses and are not part of the repository.
