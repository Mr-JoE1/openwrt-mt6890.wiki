# Architecture

The port has two halves. The **vendor half** is the boot chain and everything bound to the vendor kernel: preloader,
LK, the `boot_a`/`boot_b` Android boot images (stock Linux 4.19.205 + DTB), the modem firmware, the 136 stock kernel
modules and the stock userspace tools the modules and modem need (`mipc_wan_cli`, `dd-nand`, the Lua Wi-Fi stack,
`datconf`). None of it is rebuilt. The boot partitions are never written, and the vendor files are imported locally
from the owner's own dump, sha256-pinned, into four git-ignored packages (`vendor-kernel-4.19.205`,
`vendor-modem-stack`, `vendor-mtwifi-fw`, `vendor-compat-libs`).

The **open half** is what this repository publishes: an OpenWrt 24.10 target (`target/linux/mt6890`, subtarget
`vk419`, device `dlink_dwr-2000m-a3`) and three shell packages. The target builds the 24.10 toolchain and headers but
no kernel, and its image recipe emits only a rootfs. The packages connect 24.10's generic frameworks to the vendor
tools: a netifd protocol handler for cellular (`mt6890-mtkmipc`), a netifd wireless handler for Wi-Fi
(`mt6890-mtkwifi`), and sysupgrade platform hooks plus A/B boot control (`mt6890-sysupgrade`).

On the device, the stock kernel boots whichever rootfs slot the `misc` boot record selects. That slot holds the
24.10 UBI image: a squashfs root with a UBIFS overlay. procd brings up the 24.10 userspace, and netifd discovers the
two plugins, so the integrated 5G modem and the MT7915 Wi-Fi come up through standard `/etc/config/network` and
`/etc/config/wireless`. Kernel feature gaps are handled in userspace: fw3 + `iptables-legacy` (no `NF_TABLES`),
swconfig (no DSA), no `procd-ujail`/`procd-seccomp`, and a custom Wi-Fi handler (no cfg80211).

## Build chain

```mermaid
flowchart LR
    A["Owner's stock rootfs dump (tar)"] --> B["scripts/import-stock.sh (sha256-pinned)"]
    M["Stock modules-4.19.205 tarball"] --> B
    B --> V1["vendor-kernel-4.19.205 (136 .ko)"]
    B --> V2["vendor-modem-stack"]
    B --> V3["vendor-mtwifi-fw"]
    B --> V4["vendor-compat-libs"]
    T["target/linux/mt6890 (no-op kernel)"] --> O["OpenWrt 24.10.8 build (~200 pkgs)"]
    P["package/mt6890-* (mtkmipc, mtkwifi, sysupgrade)"] --> O
    V1 --> O
    V2 --> O
    V3 --> O
    V4 --> O
    O --> S["squashfs-xz rootfs"]
    S --> U["ubinize: vol rootfs + rootfs_data"]
    U --> I["64 MiB UBI factory-rootfs.bin"]
    I --> F["A/B flash: inactive rootfs_a / rootfs_b"]
    F --> K["Boots on stock 4.19.205 kernel"]
    K --> N["netifd loads proto mtkmipc + mtwifi"]
```

The vendor import step (`import-stock.sh`) belongs to the development workflow and is not published; the only
published script is `scripts/ab_guard.sh` (see [[Modules-Scripts]]). The image recipe is in [[Modules-Target-Vk419]].

## Runtime boot

```mermaid
flowchart TD
    PL["Preloader: pick slot by misc priority / tries"] --> LK["LK"]
    LK --> BA["boot_a: stock 4.19.205 kernel + DTB"]
    BA --> UB["ubi.mtd=29: UBI on rootfs_a"]
    UB --> RO["/dev/ubiblock0_0: squashfs rootfs"]
    RO --> OV["rootfs_data: UBIFS overlay"]
    OV --> PD["procd + /etc/inittab (ttyS0 console)"]
    PD --> LN["init.d/mt6890-links (START=10): /dev/mtd/name links"]
    PD --> UD["uci-defaults: 90-mt6890-defaults, 95-mt6890-uci-migrate"]
    PD --> NF["netifd"]
    PD --> BO["init.d/mt6890-bootok (START=96): clear running slot tries"]
    NF --> PM["proto mtkmipc: mipc_wan_cli data call"]
    NF --> WL["wireless mtwifi: datconf + /sbin/wifi"]
    PM --> CC["ccmniN cellular WAN"]
    WL --> WF["ra0 (2.4 GHz) / rai0 (5 GHz)"]
```

Slot A is shown; slot B is the same with `boot_b` and `ubi.mtd=42` (`rootfs_b`). Which slot booted is read back
from `/proc/cmdline` (`ubi.mtd=<num|name>`) by `mt6890_slot_booted` in `lib/upgrade/mt6890-bootctl.sh`.

## A/B slot state machine

The record is 16 bytes at offset 2048 of `misc`: magic `00 41 42 30`, then per slot priority / tries / success /
uptype (A at +8..+11, B at +12..+15), in four copies 256 KiB apart. The slot with the higher priority byte boots
next (`mt6890_slot_active`). Switching to slot X writes X prio `0f`, X tries `03`, X success `00` and the other
slot's prio `0e` (`mt6890_bc_payload`). A good boot clears only the running slot's tries byte (`mt6890_bc_bootok`).
The preloader counts boots and falls back after its threshold; that threshold is unverified on this unit (X28
decodes 6, see [[Porting-Analysis]] §10 U9).

```mermaid
stateDiagram-v2
    [*] --> RunningA
    RunningA --> PendingB: sysupgrade / bootctl set b (B prio 0f, tries 03, A prio 0e)
    PendingB --> BootTryB: reboot, preloader selects B (higher prio)
    BootTryB --> RunningB: boot OK, mt6890-bootok sets B tries 00
    BootTryB --> BootTryB: boot fails, preloader counts a try
    BootTryB --> RunningA: tries threshold reached, fallback to A
    RunningB --> PendingA: sysupgrade / bootctl set a or rollback
    PendingA --> BootTryA: reboot, preloader selects A
    BootTryA --> RunningA: boot OK, mt6890-bootok sets A tries 00
    BootTryA --> BootTryA: boot fails, preloader counts a try
    BootTryA --> RunningB: tries threshold reached, fallback to B
```

`success` is never written to `01` (stock convention, kept on purpose), so the fallback stays armed for every upgrade.
Details of each transition are in [[Modules-Sysupgrade]] and [[Diagrams-Sequences]].

## Key Design Decisions

* **No-op kernel.** `KERNEL_PATCHVER:=6.6` exists only for the toolchain, `linux-headers` and `.vermagic`;
  `Kernel/CompileModules` and `Kernel/CompileImage` are redefined to touch placeholders. No vmlinux is ever compiled,
  which removes the kernel compile from every build (estimated at roughly 40 min per full build; the published
  sources only state "a fraction of the time" of a normal target) and removes the risk of a self-built kernel that
  doesn't boot. `CONFIG_STRIP_KERNEL_EXPORTS` must stay unset because its rule runs `make vmlinux`.
* **Rootfs-only image, no kernel artifact.** The device recipe sets `KERNEL :=`, `KERNEL_INITRAMFS :=` and
  `KERNEL_IN_UBI :=` empty. The factory image is `append-ubi` padded with `0xff` to 67,108,864 B. The sysupgrade tar
  is `sysupgrade-<board>/{CONTROL,root,root.sha256}` with no kernel member. One generic `include/image.mk` line had to
  stop requiring a kernel file (see [[Lessons]] §2).
* **`pci` in `FEATURES` enables `alsa-lib`.** The vendor modem stack needs `libasound.so.2`. 24.10's `alsa-lib`
  depends on `AUDIO_SUPPORT`, which `PCI_SUPPORT` selects, and `target-metadata.pl` reads only `FEATURES`, so the
  target uses `FEATURES:=squashfs nand ubifs pci pcie` (bare `PCI_SUPPORT:=y` is ignored).
* **flock-serialised data calls.** Every `mipc_wan_cli` call in `mtkmipc.sh` runs under `flock -w 120` on
  `/var/run/mtkmipc.lock`, one modem request at a time across all interfaces. Stock locked only secondary PDNs.
* **Partitions by name, switch last.** All MTD access resolves names from `/proc/mtd`. `misc` is written only after
  the new slot is written, `ubiattach`-verified and has received the config, and every copy is read back.
* **Kernel gaps matched in userspace.** `DEFAULT_PACKAGES` adds `firewall iptables-legacy ip6tables-legacy swconfig`
  and removes `firewall4 nftables kmod-nft-offload procd-ujail procd-seccomp wpad-basic-mbedtls iw kmod-mt7915e`.
