# Module: `target/linux/mt6890/` (subtarget `vk419`)

The OpenWrt 24.10 target for MT6890 CPEs that run the **stock vendor 4.19.205 kernel**. It builds a normal 24.10
toolchain and userspace and **no kernel**. The image is rootfs-only. See [[Architecture]] for how it fits together.

```
target/linux/mt6890/
├── Makefile                      board, CPU, FEATURES, DEFAULT_PACKAGES, no-op kernel overrides
├── config-6.6                    minimal headers-only kernel config (never shipped)
├── vk419/target.mk               subtarget "Vendor 4.19 kernel"
├── image/Makefile                Device/dlink_dwr-2000m-a3: rootfs-only UBI + sysupgrade.tar
└── base-files/etc/
    ├── board.d/01_leds           LED defaults
    ├── board.d/02_network        switch0 VLANs, lan, wan = mtkmipc
    ├── inittab                   rcS + ttyS0 console
    ├── init.d/mt6890-links       /dev/mtd/<name> and /dev/block/<name> links
    └── uci-defaults/90-mt6890-defaults   hostname / timezone
```

## Public API (what a reuser configures)

| Surface | Value | Where |
|---|---|---|
| Target / subtarget / device | `mt6890` / `vk419` / `dlink_dwr-2000m-a3` | `Makefile`, `vk419/target.mk`, `image/Makefile` |
| menuconfig path | MediaTek MT6890 (T750) → Vendor 4.19 kernel → D-Link DWR-2000M A3 | `BOARDNAME`s |
| CPU | `ARCH:=aarch64`, `CPU_TYPE:=cortex-a55`, `CPU_CFLAGS_cortex-a55:=-mcpu=cortex-a55` | `Makefile` |
| FEATURES | `squashfs nand ubifs pci pcie` | `Makefile` |
| Kernel version (headers only) | `KERNEL_PATCHVER:=6.6` | `Makefile` |
| `SUPPORTED_DEVICES` | `dlink,dwr-2000m-a3 mediatek,evb6890v1_64_cpe_nand` | `image/Makefile` |
| UBI geometry | `BLOCKSIZE 256k`, `PAGESIZE 4096`, `VID_HDR_OFFSET 4096`, `UBINIZE_OPTS -E 5`, `IMAGE_SIZE 64m` | `image/Makefile` |
| Images | `factory-rootfs.bin`, `sysupgrade.tar` | `image/Makefile` |
| `DEVICE_PACKAGES` | `vendor-kernel-4.19.205 vendor-mtwifi-fw vendor-modem-stack vendor-compat-libs alsa-lib mt6890-mtkmipc mt6890-mtkwifi mt6890-sysupgrade` | `image/Makefile` |

The four `vendor-*` packages are local-only (git-ignored, filled from your own dump). They are not part of this tree.

## `Makefile`

* **Identity:** `BOARD:=mt6890`, `BOARDNAME:=MediaTek MT6890 (T750)`, `SUBTARGETS:=vk419`.
* **CPU:** `include/target.mk` only knows `generic`/`cortex-a53` for aarch64, so `CPU_CFLAGS_cortex-a55` is defined
  before `target.mk` is included (stock userspace is `aarch64_cortex-a55_neon-vfpv4`).
* **FEATURES / PCI / PCIe / audio:** the hardware has PCIe (MT7531 switch `14c3:4d75`, MT7915 `14c3:7915`). `pci`
  sets `PCI_SUPPORT`, which selects `AUDIO_SUPPORT` in `target/Config.in`, and `alsa-lib` (needed by the vendor
  modem stack for `libasound.so.2`) depends on `AUDIO_SUPPORT`. `target-metadata.pl` reads only `FEATURES`; a bare
  `PCI_SUPPORT:=y` variable has no effect.
* **DEFAULT_PACKAGES:** the stock kernel lacks `NF_TABLES`, `CFG80211`, `NAMESPACES`, `SECCOMP` and `NET_DSA`, so:
  `+firewall +iptables-legacy +ip6tables-legacy +swconfig`, and
  `-firewall4 -nftables -kmod-nft-offload -procd-ujail -procd-seccomp -wpad-basic-mbedtls -iw -kmod-mt7915e`.
* **No-op kernel:** `include/kernel-build.mk` defines `Kernel/CompileModules` and `Kernel/CompileImage` with plain
  `define`, so redefining them after `include target.mk` and before `$(eval $(call BuildTarget))` overrides them for
  this target only:
  * `Kernel/Prepare` and `Kernel/Configure` stay default. They unpack and configure the 6.6 tree, which produces
    `.vermagic` and `user_headers`. No compiler runs on the kernel.
  * `Kernel/CompileModules` only creates empty `modules.builtin` and `modules.builtin.modinfo` so that
    `package/kernel/linux` installs.
  * `Kernel/CompileImage` creates an empty placeholder `$(LINUX_KERNEL)` (`$(KDIR)/vmlinux`) so `image.mk`'s
    prerequisite exists. Nothing from it reaches an image because the device has `KERNEL :=`.
  * `CONFIG_STRIP_KERNEL_EXPORTS` must stay unset: its `symtab.h` rule runs `make vmlinux`.

## `vk419/target.mk`

`SUBTARGET:=vk419`, `BOARDNAME:=Vendor 4.19 kernel`. The description states the contract: boot_a/boot_b are not
rebuilt, userspace is OpenWrt, and the kernel modules are the stock `.ko` set repackaged from the owner's own
backup under `package/vendor/`.

## `image/Makefile` (rootfs-only)

* **`Device/Default`:** `FILESYSTEMS := squashfs`; `KERNEL :=`, `KERNEL_INITRAMFS :=`, `KERNEL_IN_UBI :=` and
  `DEVICE_DTS :=` all empty. `KERNEL_NAME` stays `vmlinux` and points at the empty placeholder.
* **`Device/dlink_dwr-2000m-a3`:** vendor D-Link, model `dwr-2000m`, variant `a3`, plus the geometry from the table
  above (stock `rootfs_a.img`: PEB 256 KiB, min-I/O 4096, VID header at 4096, so LEB 253,952 B; slot = 64 MiB).
* **Volumes:** `append-ubi` (`scripts/ubinize-image.sh`) emits two **dynamic** volumes: vol 0 `rootfs` (squashfs)
  and vol 1 `rootfs_data` (autoresize, formatted UBIFS by fstools on first boot).
* **`IMAGE/factory-rootfs.bin`** = `append-ubi | check-size 64m | mt6890-pad-ff 67108864`.
  `Build/mt6890-pad-ff` pads with `0xff` (the erased-NAND value) because the generic `pad-to` uses `dd conv=sync`,
  which pads with `0x00`. It fails the build if the image is already larger than the target size.
* **`IMAGE/sysupgrade.tar`** = `append-ubi | check-size 64m | mt6890-sysupgrade-tar`.
  `Build/mt6890-sysupgrade-tar` writes the standard NAND layout **without a kernel member**:
  `sysupgrade-<board>/CONTROL` (`BOARD=<device>`), `sysupgrade-<board>/root` (the UBI image) and `root.sha256`,
  tarred with sorted names, numeric owner 0 and `SOURCE_DATE_EPOCH` mtime when set.
* `TARGET_DEVICES += dlink_dwr-2000m-a3`.

Build output: `bin/targets/mt6890/vk419/openwrt-mt6890-vk419-dlink_dwr-2000m-a3-squashfs-factory-rootfs.bin`
(64 MiB) and `...-squashfs-sysupgrade.tar`.

## `config-6.6` (headers-only)

49 lines: `ARM64` with 4K pages, VA 39 / PA 48 bits, 3 page-table levels, `NR_CPUS=4`, GICv3, arch timer, PSCI,
`SERIAL_8250_MT6577` console with `CMDLINE="console=ttyS0,921600n1"` taken from the bootloader, and
`SQUASHFS(_XZ)`, `UBIFS_FS`, `MTD_UBI`, `MTD_UBI_BLOCK`. It exists only to configure the unpacked 6.6 tree so headers
and `.vermagic` are produced. It is never compiled into a kernel or shipped.

## base-files

| File | What it does |
|---|---|
| `etc/board.d/01_leds` | For `dlink,dwr-2000m-a3` / `mediatek,evb6890v1_64_cpe_nand`: LED defaults using the names seen in `/sys/class/leds` on stock (`gpio_leds` `led9501`…`led9515` plus the MT6330 isink RGB). Power green on, everything else off: power R/G/B, Wi-Fi R/G/B, SIM, cellular status/data/RAT, NR RSSI R/G/B, LTE RSSI R/G/B. `led9515` carries two functions (`blue:power`, `red:wifi-led`) under separate sysfs names. |
| `etc/board.d/02_network` | `ucidef_add_switch switch0 "0:lan:1" "1:lan:2" "2:lan:3" "3:lan:4" "5t@eth0"`, then `mt6890_per_port_vlans` rewrites the generated roles so each LAN port gets its own VLAN (stock: vlan N = port N-1 + `5t`, vid N), because `ucidef_add_switch` would merge all LAN ports into one VLAN. `lan` = `eth0.1 eth0.2` (stock bridge). `wan` = `protocol mtkmipc`. `config_generate` won't create `network.wan` for an unknown proto without a device; the packages' uci-defaults handle that. Port labels and the role of port 4 / `eth1` are unverified. |
| `etc/inittab` | `::sysinit:/etc/init.d/rcS S boot`, `::shutdown:/etc/init.d/rcS K shutdown`, `ttyS0::askfirst:/usr/libexec/login.sh`. |
| `etc/init.d/mt6890-links` | `START=10`, procd. Replaces the stock script that hard-codes mtd numbers. Parses `/proc/mtd` and creates `/dev/mtd/<name>` → `/dev/mtdN` and `/dev/block/<name>` → `/dev/mtdblockN`. Names with `/`, `.` or `..` are skipped; existing correct links are left alone. If the cmdline carries `bootslot=a|b` (unverified on this unit), it also creates active-slot aliases (`<name>` for `<name>_<slot>`). |
| `etc/uci-defaults/90-mt6890-defaults` | For this board: `system.@system[0].hostname='MobileRouter'`, `zonename='Asia/Dubai'`, `timezone='<+04>-4'` (stock defaults), commit. Deleted by `/etc/init.d/boot` after it exits 0. |

## Related

* Packages selected by `DEVICE_PACKAGES`: [[Modules-Mtkmipc]], [[Modules-Mtkwifi]], [[Modules-Sysupgrade]].
* Why the kernel is a no-op and how the vendor modules are bundled: [[Porting-Analysis]] §1.2, §6.2.
* The `image.mk` guard patch: [[Lessons]] §2.
