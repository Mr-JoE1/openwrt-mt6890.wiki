# Flash Plan: DWR-2000M A3, stock 4.19 → OpenWrt 24.10 (vk419)

The procedure for the first install of the 24.10 image on a unit running stock firmware. It writes **only** the
idle A/B rootfs slot and the `misc` boot record. Every write is gated on a read-back of the previous step.

> **Status:** prepared, not yet executed on hardware. Steps and expected values below come from the stock scripts,
> the image build and 243 mocked tests. The three hardware-only unknowns are listed under [Known unknowns](#known-unknowns).

## The artefact

| | |
|---|---|
| File | `openwrt-mt6890-vk419-dlink_dwr-2000m-a3-squashfs-factory-rootfs.bin` |
| Size | 67,108,864 B (64 MiB, `0xff`-padded) |
| Format | UBI, PEB 262,144 / VID header 4096 / data 8192 / LEB 253,952, 256 PEB |
| Volumes | `rootfs` (dynamic; squashfs-xz, OpenWrt 24.10.8 userspace + 136 stock 4.19.205 modules) · `rootfs_data` (dynamic, autoresize; UBIFS formatted on first boot) |
| Reference build sha256 | `065c67d72bcd380aa7d3828feb10dd80c6b62ad364138aa7c9807d84f1022e35` |
| Verified by | `scripts/verify-image.py`: EC/VID header CRCs, volume table, squashfs extraction, 136/136 module hashes, A/B guard |

Your own build will have a different sha256 (timestamps, your stock inputs). Record yours and verify that exact value.

## Why it's safe

* **The running stock slot is never touched.** On the reference unit stock runs from slot **B** (`rootfs_b`, mtd42;
  `/proc/cmdline` shows `ubi.mtd=42`). 24.10 goes to the idle slot **A** (`rootfs_a`, mtd29). Always confirm which slot is
  running first; if your unit runs from A, swap every A/B in this plan.
* **Nothing else changes**: boot_a/boot_b kernels (4.19.205), preloader, LK, TEE, modem firmware, NV and calibration
  partitions, `user_data`.
* **The boot record is switched last**, through the stock `dd-nand` mechanism (imported from the stock rootfs and
  sha256-pinned), and every one of its four copies is read back.
* **Automatic fallback**: the new slot gets `tries = 03`. If it fails to boot, the preloader's tries counter
  returns the unit to the untouched stock slot.
* **Recoverable from any running Linux**: a wrong record can be fixed with `mt6890-bootctl set <slot>` (24.10) or the
  equivalent raw `dd-nand` write (stock). This matters because the preloader download agent can't write `misc`.

## Known unknowns

All three **fail closed**: in every case the unit boots the untouched stock slot.

| Unknown | Why it's believed fine | If wrong |
|---|---|---|
| Does LK verify the rootfs *content* against `rootfs_sig_a`? | Both slots' signature partitions hold the same static MTK certificates (validity 2015–2035); the X28 analysis found no content check | LK refuses slot A → fallback to B |
| Does LK rewrite `ubi.mtd=` to 29 for slot A? | LK carries `bootslot=a/b` strings; B already boots with `ubi.mtd=42` | slot A doesn't mount root → tries exhausted → B |
| Preloader tries threshold | X28 decodes 6; we write 3 | fallback happens sooner or later, but it happens |

## Prerequisites

* A flashing PC on the router's LAN, SSH access to the stock firmware.
* The image on the flashing PC, with its sha256 recorded, and the first/last 1 KiB hexdumps of the file saved for comparison.
* Optional but recommended: UART at 1.8 V, 921600 8N1, to watch the first boot.

## Steps

### 1. Back up (writes only to `/tmp` and the flashing PC)

```sh
# on the router (stock)
tar czf /tmp/stock-config-backup.tgz /etc /data
dd if=/dev/mtd3 bs=1 skip=2048 count=16 2>/dev/null | od -A d -t x1 > /tmp/misc-record-before.txt
for o in 264192 526336 788480; do dd if=/dev/mtd3 bs=1 skip=$o count=16 2>/dev/null | od -A d -t x1; done >> /tmp/misc-record-before.txt
{ cat /proc/cmdline; cat /proc/mtd; } > /tmp/pre-flash-state.txt
```

Copy all three files to the flashing PC (`scp`). Confirm in `/proc/cmdline` which slot is running (`ubi.mtd=42` = B),
and that all four `misc` copies start with `00 41 42 30`.

### 2. Transfer the image

Serve the file from the flashing PC over HTTP and `wget` it into the router's `/tmp` (64 MiB of RAM-backed storage).
The stock firmware has no `sha256sum`, so the integrity gate is:

* size is exactly 67,108,864 B, **and**
* `hexdump -C` of the first and last 1 KiB match the hexdumps taken on the flashing PC.

### 3. Flash slot A

```sh
mtd erase rootfs_a
mtd write /tmp/img.bin rootfs_a          # 64 MiB, a few minutes
```

Then write the boot record for slot A: priority `0f`, tries `03`, success `00` for A, B's priority set to `0e`,
every other byte unchanged. Use the exact `dd-nand` invocation of the stock `bootctrl.sh` (8 bytes at seek 2056 plus the
three copies at +256 KiB/+512 KiB/+768 KiB). Don't run the stock helper functions themselves: they contain a
positional-parameter bug that corrupts the B bytes (see [Porting Analysis §7.2](Porting-Analysis#72-stock-sysupgrade-step-by-step)).
Read back all four copies and byte-compare them with the intended record. **Do not reboot unless all four match.**

### 4. Reboot

`reboot`, then wait about 90 s.

### 5. Verify the new root

| Check | Expected |
|---|---|
| `grep -o 'ubi.mtd=[^ ]*' /proc/cmdline` | `ubi.mtd=29` |
| `mt6890-bootctl status` | `active=a booted=a copies_consistent=yes` |
| `uci show network.wan` | `proto='mtkmipc'` (the migration ran) |
| `wifi status` | `ra0` (2.4 GHz) and `rai0` (5 GHz) once enabled; default SSIDs `DWR-2000M` / `DWR-2000M-5G` |
| `ifstatus wan` | cellular data call up (mtkmipc via the stock `mipc_wan_cli`) |
| `ls /lib/modules/4.19.205 \| wc -l` | `136` |
| `logread \| grep mt6890-bootok` | tries reset for slot A |

The default wireless config ships disabled with a placeholder key. Set your own key and enable the radios before
`wifi`. Keep a wired or still-associated client until the new SSIDs are confirmed.

### 6. Re-apply the cellular settings

The first install from stock writes no config. Re-enter the APN, auth, user, password and IP type from the backed-up
stock config on `network.wan` (`uci set network.wan.apn=…` etc.), then `uci commit network; ifup wan`. Alternatively,
restore a stock `/etc/config/network` and copy `95-mt6890-uci-migrate` back into `/etc/uci-defaults/` before a reboot
so the migration converts it.

### 7. Success criteria (all must hold)

Boots from A; bootctl consistent; both Wi-Fi bands up with your SSIDs; cellular data up; 136 modules; config migrated;
`mt6890-bootok` logged a tries reset. Then reboot once more and confirm the unit **stays** on A.

## Rollback

| Situation | Action |
|---|---|
| A doesn't boot | Wait: the preloader falls back to B after the failed tries. A hard power-cycle speeds it up. A keeps the failed image for inspection. |
| A boots but is unusable | From 24.10: `mt6890-bootctl set b && reboot` (or `mt6890-bootctl rollback`). |
| Back on stock B, record still selects A | Write B's priority/tries via the raw stock `dd-nand` record write, read back, reboot. |
| Config needed on stock again | Restore `/tmp/stock-config-backup.tgz` (stock `/etc` + `/data`); the original `misc` bytes are in `misc-record-before.txt`. |

Note: once 24.10 runs from A, the next `sysupgrade` targets the *other* slot, which is stock B. Stock fallback exists
only until that first 24.10 → 24.10 upgrade. Keep a full partition backup before doing it.

## Later upgrades (24.10 → 24.10)

```sh
sysupgrade -v /tmp/openwrt-mt6890-vk419-dlink_dwr-2000m-a3-squashfs-sysupgrade.tar
# or a dry run that prints the plan and writes nothing:
MT6890_DRYRUN=1 sh -c '. /lib/upgrade/platform.sh; platform_pre_upgrade IMG; platform_do_upgrade IMG'
```

`platform.sh` picks the slot that is not running, erases and writes it, verifies with `ubiattach` (both volumes must be
present), stores the config backup in the new slot's `rootfs_data`, and only then switches `misc`. Manual equivalent
(A running): `mtd erase rootfs_b; mtd write IMG rootfs_b; mt6890-bootctl set b; reboot`.

## What does NOT change

Stock slot B, boot_a/boot_b kernels (4.19.205), preloader, LK, TEE, modem firmware and all modem/NV partitions,
`user_data`. Only `rootfs_a` and the `misc` A/B record are written.
