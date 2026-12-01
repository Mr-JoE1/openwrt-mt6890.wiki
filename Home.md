# OpenWrt 24.10 for the D-Link DWR-2000M A3 (MediaTek MT6890)

![](https://github.com/Mr-JoE1/openwrt-mt6890/raw/main/docs/brand/hero.png)

The D-Link DWR-2000M hardware revision A3 is a 5G CPE on the MediaTek MT6890 (Dimensity T750). Its vendor firmware is
OpenWrt 19.07 on a heavily patched Linux 4.19.205. This project replaces the **userspace** with **OpenWrt 24.10.8**,
built as a regular source target (`mt6890/vk419`) whose kernel step is a no-op: the stock kernel, bootloaders and modem
firmware stay exactly as shipped. The output is one 64 MiB rootfs-only UBI image written to the idle A/B slot, so the
stock firmware stays one reboot away.

## Status — v3.2.3 (2026-12-01), validated on hardware

| | |
|---|---|
| Image | `img-v3.2.3.bin`, sha256 `fd4006f6…`, 250 packages — [release](https://github.com/Mr-JoE1/openwrt-mt6890/releases/tag/v3.2.3) |
| Cellular / Wi-Fi / A/B / LuCI | working; cold-power-cycle validated on both slots since v3.2.2 |
| Catalog (VPN, SQM, mwan3, DoH, diagnostics) | in the image, exercised on the device: `device-validate.sh` **102 checks, 99 passed, 0 failed, 3 skipped** |
| Mocked tests | 1,426 cases, 0 failed (`mtkmipc` 1009, `sysupgrade` 158, `mtkwifi` 259) + script suites |
| Install | one-liner on your PC, or manual — [[Installing]] |

## User guide

| Page | Covers |
|---|---|
| [[Installing]] | the one-liner, manual first install from stock, upgrading between releases |
| [[Stock-SSH]] | how the stock firmware gates SSH (`dropbear` PasswordAuth), the hidden *More → Service* switch, the web API, the `ssh-rsa` host-key options |
| [[Recovery]] | the A/B fallback decision table, going back to stock, and the things that look broken but are not (ubus socket, 5 vs 6 signatures, SQM device, BF-CBC) |
| [[Validating]] | `device-validate.sh`: the 102 checks and how to read a run |
| [[Catalog]] | what is in the image, what installs with `opkg`, what the kernel provably cannot do |
| [[Etisalat-UAE]] | **UAE / Etisalat (e&) users:** is your unit the right one, and what OpenWrt gives you on 5G Home |

## Engineering

| Page | Covers |
|---|---|
| [[Architecture]] | system shape, build chain, runtime boot, A/B slot state machine, key design decisions |
| [[Getting-Started]] | building the image from a 24.10 tree with your own vendor dump; running the test suites |
| [[Modules-Target-Vk419]] | `target/linux/mt6890/`: target Makefile, `vk419`, image recipe, base-files |
| [[Modules-Mtkmipc]] | `package/mt6890-mtkmipc`: the cellular netifd proto, options, data-call protocol, tests |
| [[Modules-Mtkwifi]] | `package/mt6890-mtkwifi`: the `mtwifi` wireless handler, default config, LuCI shim, tests |
| [[Modules-Sysupgrade]] | `package/mt6890-sysupgrade`: `platform.sh`, `mt6890-bootctl`, `mt6890-bootok`, UCI migration, tests |
| [[Modules-Scripts]] | `scripts/`: ab_guard, verify-image, kmod-provides, publish-feed, device-validate, install |
| [[Diagrams-Sequences]] | sequence diagrams: data-call bring-up, A/B sysupgrade with fallback, bootok, first-boot migration |
| [[Flash-Plan]] | the first-install procedure as designed and then executed, with its read-back gates and rollback |
| [[Porting-Analysis]] | the full reverse-engineering record: kernel, modules, DTB, A/B record, MIPC, risks |
| [[Lessons]] | what the port taught, in the order it happened |

## Key concepts

* **No-op kernel.** The vendor modules import symbols that exist only in the vendor vmlinux and `MODVERSIONS=y`
  CRC-checks each one, so the kernel cannot be rebuilt. The target declares `KERNEL_PATCHVER:=6.6` only so the toolchain
  and headers build; `Kernel/CompileModules` and `Kernel/CompileImage` are overridden to placeholders and no 6.6 kernel
  is compiled or shipped.
* **Rootfs-only 64 MiB UBI** with two dynamic volumes (`rootfs` squashfs-xz, `rootfs_data` UBIFS overlay formatted on
  first boot); geometry identical to the stock slot (PEB 256 KiB, VID header at 4096, LEB 253,952 B, 256 PEB).
* **A/B with fallback.** `rootfs_a` (mtd29) / `rootfs_b` (mtd42) selected by a 16-byte record in `misc` (4 copies). An
  upgrade writes the idle slot, verifies it and switches the record **last** with `tries = 03`; if the slot does not
  boot, the preloader falls back. `mt6890-bootctl confirm` disarms the counter after you have seen the unit work.
* **136 vendor modules, 145 honest `kmod-*` PROVIDES.** `vendor-kernel-4.19.205` ships the stock modules with
  `Provides: kernel (=4.19.205)` plus the generated list of kernel features (`scripts/kmod-provides.py`), so 24.10
  packages resolve without fake modules. Vendor binaries are never published; each builder imports them from their own unit.
* **netifd plugins for the stock daemons.** Cellular is a protocol handler (`proto mtkmipc`) over `mipc_wan_cli`; Wi-Fi
  is a wireless handler (`mtwifi`) rendering UCI into the stock `.dat` profiles and driving the stock `/sbin/wifi`.

## Support

This port is maintained in spare time, on hardware the vendor dropped. If it helped, you can
[buy me a coffee ☕](https://buymeacoffee.com/mrjo3) — it funds the next teardown.

## Author

Maher ([@Mr-JoE1](https://github.com/Mr-JoE1)). MIT; vendor binaries keep their original licenses and are not part of
the repository.
