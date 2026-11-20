# Module: `package/mt6890-sysupgrade` (A/B upgrade, boot control, migration)

24.10 sysupgrade platform hooks for the MT6890 A/B layout, a boot-slot control tool, a good-boot marker and a
one-shot stock → 24.10 UCI migration.

| | |
|---|---|
| Package | `mt6890-sysupgrade` (`SECTION base`, `PKGARCH all`) |
| Depends | `+mtd +ubi-utils +vendor-modem-stack` (the last one provides the stock `dd-nand` misc writer; local-only) |
| Tests | `tests/run.sh` + `tests/mock/*`: **120 cases** (89 sysupgrade/bootctl/migration + 31 bootok) |

| Installed file | Mode | Role |
|---|---|---|
| `/lib/upgrade/mt6890-bootctl.sh` | 644 (sourced) | the single source of truth for the `misc` record |
| `/lib/upgrade/platform.sh` | 644 (sourced) | sysupgrade hooks |
| `/usr/bin/mt6890-bootctl` | 755 | CLI: `status`, `set <a\|b>`, `rollback`, `bootok` |
| `/etc/init.d/mt6890-bootok` | 755 | good-boot marker, `START=96` |
| `/etc/uci-defaults/95-mt6890-uci-migrate` | 755 | first-boot migration |

`mt6890-bootctl.sh` lives in `/lib/upgrade` so stage2 copies it into the sysupgrade ramfs.

## `mt6890-bootctl.sh`: the boot record

**Record format** (stock `lib/upgrade/bootctrl.sh` layout): MTD partition `misc` (found **by name** in `/proc/mtd`),
offset 2048, 16 bytes, four copies at a 256 KiB stride (2048, 264192, 526336, 788480).

| Offset | Content |
|---|---|
| +0..+3 | magic `00 41 42 30` (`\0AB0`) |
| +4..+7 | (unused here) |
| +8 / +9 / +10 / +11 | A priority / tries / success / uptype |
| +12 / +13 / +14 / +15 | B priority / tries / success / uptype |

| Function | Behaviour |
|---|---|
| `mt6890_bc_get` | `misc` must be large enough for 4 copies; read every copy with `dd` (no `nanddump` in 24.10); each must be 16 bytes and carry the magic, else refuse. Prints copy 0. |
| `mt6890_slot_active` | the slot with the higher priority byte (the one the preloader boots next); equal priorities are an error |
| `mt6890_slot_booted` | the **running** slot, from `/proc/cmdline` `ubi.mtd=<num\|name>` mapped through `/proc/mtd` to `rootfs_a` / `rootfs_b` |
| `mt6890_bc_payload <rec> <slot>` | new bytes +8..+15: target prio `0f`, tries `03`, success `00`; other prio `0e`; both uptypes and the other slot's tries/success unchanged |
| `mt6890_bc_set <a\|b>` | no-op if the record already selects the slot and all copies agree; else write the 8 bytes at +2056 of every copy with `dd-nand` and read every copy back (magic + payload) |
| `mt6890_bc_bootok <a\|b>` | if any copy has a non-zero tries byte for that slot: write **one byte** `00` at +9 (A) or +13 (B) of every copy, then read back and require that only that byte changed. Idempotent. |
| `mt6890_bc_consistent` | `yes` if all four copies are identical |

Without `dd-nand` nothing is written (no substitute writer). `MT6890_DRYRUN=1` prints each planned write instead.
The stock switch code has a positional-parameter bug (`$10` parsed as `${1}0`) that writes B's priority as `0x10`;
the port writes the documented intent, never that value ([[Porting-Analysis]] §7.2).

## `mt6890-bootctl` (CLI)

| Command | Effect |
|---|---|
| `status` | `active=`, `reserved=`, `booted=`, `source=misc:<dev>+2048`, both slots' four bytes, `copies_consistent=` |
| `set <a\|b>` | make the slot the next-boot slot (tries 3); prints `next boot: slot X` |
| `rollback` | select the slot that is **not** running (falls back to the misc active slot if the cmdline is unusable); prints `reboot to apply`, does not reboot |
| `bootok` | tries := `00` for the running slot, **only** if it is proven from the cmdline; otherwise rc 1 and nothing is written |

## `platform.sh` (sysupgrade hooks)

24.10 call sites: `platform_check_image` (`validate_firmware_image`), `platform_pre_upgrade` (`stage2`, real root),
`platform_do_upgrade` (`do_stage2`, ramfs), `platform_copy_config` (`do_stage2`). There is **no post-upgrade hook**:
`do_stage2` reboots right after `copy_config`, so the slot switch runs at the very end of `platform_do_upgrade`.
`RAMFS_COPY_BIN` adds `/usr/sbin/dd-nand tr head`.

| Hook | Behaviour |
|---|---|
| `platform_check_image` | **UBI factory image** (magic `UBI#`): size ≤ `rootfs_a`, eraseblock-aligned, EC header at PEB 1, volume table names `rootfs` + `rootfs_data`. **Stock sysupgrade tar** (gzip): exactly one `*.squashfs` member (plus optional `root_ro*.sig`), which must itself be UBI and fit the slot; tars with other members (e.g. `boot.img`) are refused. Anything else: unknown format. |
| `platform_pre_upgrade` | `mt6890_select`: the running slot from the cmdline, else the misc active slot; target = the other one. Disagreement (pending switch or fallback) logs a warning and still targets the slot that is not running. Equal priorities with no cmdline → refused. Writes the intent file `/tmp/mt6890-sysupgrade.intent` (`current target source part mtd type`). |
| `platform_do_upgrade` | Re-checks before the first write: intent present, `part` still maps to the same mtd, target is not the running root, misc readable, `dd-nand` present, image type unchanged. UBI: `mtd erase <part>`, then only the used (non-`0xff`) eraseblocks streamed to `mtd write - <part>`, raw md5 readback (warning only), `ubiattach` must show `rootfs` + `rootfs_data`, the config backup is copied into the new slot's `rootfs_data/sysupgrade.tgz`, `ubidetach`. Stock tar: the member is streamed to `mtd write`, attach check only, config not carried. **Last:** `mt6890_bc_set <target>` and a readback that the record now selects it; `switched=<slot>` appended to the intent. |
| `platform_copy_config` | no-op if `config=` is already in the intent (normal path); otherwise attach and copy |

Deliberate deltas from stock: misc read with `dd`; only the rootfs partition is written (no boot/lk/modem, no clone of
the other slot's partitions); `boot_para` is not erased; config goes to the new slot's `rootfs_data` (24.10
convention) instead of `/data`. Dry run: `MT6890_DRYRUN=1` (also `MT6890_PROC_MTD`, `MT6890_CMDLINE`,
`MT6890_DEVDIR`, `MT6890_SYSUBI`, `MT6890_INTENT`, `MT6890_LIB` for tests).

## `init.d/mt6890-bootok` (tries reset on a good boot)

`START=96`, after `S95done`. `start()` launches `mt6890_bootok_run` **in the background** and returns 0 at once, so a
hung flash write can't block boot. It runs `/usr/bin/mt6890-bootctl bootok` and logs the result with
`logger -t mt6890-bootok`; on any failure (bootctl missing, no `misc`, unreadable or erased record, unknown running
slot, `dd-nand` failure) it logs `bootok skipped (rc=N): …` and still exits 0. It writes `00` at A 2057 / 264201 /
526345 / 788489 or B 2061 / 264205 / 526349 / 788493 and nothing else. `success` is never set to `01`, following the
stock boot-done script, so the preloader's fallback stays armed. It replaces that stock script, which is not imported
because it clones the running slot over the other (see [[Modules-Scripts]]).

## `95-mt6890-uci-migrate` (first-boot migration)

Runs once from `/etc/uci-defaults` on first boot, after preinit restored a `sysupgrade.tgz` and after
`11_network-migrate-bridges`. Every step checks before it rewrites, so a second run changes nothing. Log:
`/etc/mt6890-uci-migrate.log` plus syslog tag `mt6890-migrate`.

| Stock (19.07 / vendor UI) | 24.10 | Action |
|---|---|---|
| any `network.<s>.proto='ql_mipc'` | `proto mtkmipc` | rewritten |
| `vlan` | `pdn` | copied if `pdn` unset, then `vlan` deleted (PDN index, not 802.1Q) |
| `ifname` (`'ccmni'`) | — | deleted (mtkmipc is `no_device`; the device comes from the modem) |
| `mode` other than `1`/`2` (stock `'AUTO'`) | — | deleted (default 1 = route); `1`/`2` kept |
| `apn auth username password iptype roamingtype iaapn iaiptype iaroamingtype rattype plmn mtu auto_conf retry bearer_bitmask iabearer_bitmask` | same names | kept unchanged (carrier APN values preserved) |
| options mtkmipc doesn't know (e.g. `pppoe_username`, `static_route1`) | — | left in place, logged as unused |
| `lan`, switch VLANs, `clatd` 464xlat, loopback | — | untouched |
| `/etc/config/stoneoim` (vendor UI state: system, mobile, wireless, login, traffic, apnDefault, wps, parentalControl, openVPN) | — | file removed, section names logged |
| `/etc/config/wireless` without any `type 'mtwifi'` device | mt6890-mtkwifi default | stock file moved to `wireless.stock-migrated`, `/rom/etc/config/wireless` copied in |
| firewall `@include` of `/etc/firewall.user` without `fw4_compatible='1'` | — | logged only |

The function is literally named `drop_stoneoim` because it must match the stock UCI package name; the test suite
derives the package name from that function instead of hard-coding it.

## Test matrix (89 + 31 cases)

POSIX `sh`, no root, no network; shell under test = `dash` if present (`TEST_SHELL` overrides). Flash, UBI and reboot
are mocked by `tests/mock/{mtd,dd-nand,ubiattach,ubidetach,mount,umount,logger,reboot}`, which log argv to
`$MOCK_LOG` and operate on plain files: a fake `/proc/mtd` (`misc` mtd3, `rootfs_a` mtd29, `rootfs_b` mtd42, 4 MiB
slots), a `misc` file with four record copies, synthetic UBI images. Fixtures are inline in `run.sh`; the UCI
fixture is a stock-shaped network + vendor UI profile with placeholder carrier values. A host `uci` is compiled from
the OpenWrt uci source + host libubox (or `MT6890_TEST_UCI=`).

**P5, 89 cases**

| Group | Cases | Highlights |
|---|---|---|
| `platform_check_image` | 16 | accepts factory UBI, stock tar; rejects tar with `boot.img`, non-UBI member, random file, missing volume names, no EC at PEB 1, unaligned, oversize (with reasons); accepts the real built 64 MiB image (SKIP if not built) |
| slot selection | 9 | cmdline num and name forms, misc fallback, misc/cmdline disagreement warns, equal priorities and bad magic refused |
| `do_upgrade` factory UBI, A running | 16 | erase/write `rootfs_b` only, 5 of 8 PEBs written, `ubiattach -m 42`, config in new `rootfs_data`, 4 `dd-nand` writes at 2056/264200/526344/788488 **after** the rootfs write, payload `0e0001000f030000` in all copies, `copy_config` no-op, no reboot from platform code |
| `do_upgrade` stock tar, B running | 4 | writes `rootfs_a`, B uptype `02` kept |
| refusals / failures | 9 | no intent, intent on running slot, no `dd-nand`, UBI attach failure (misc NOT switched), `dd-nand` failure, dry run writes nothing, idempotent re-run |
| `mt6890-bootctl` | 15 | status fields, set/round trip, idempotent set, rollback both ways without reboot, dry run, usage error, erased misc, inconsistent copies detected and repaired |
| UCI migration | 16 | `ql_mipc` → `mtkmipc`, APN/plmn kept, `ifname`/`mode AUTO` dropped, `vlan 2` → `pdn 2`, lan/clatd untouched, UI profile package dropped and logged, unknown options logged, wireless replaced and kept aside, second run idempotent |
| syntax | 4 | `$TEST_SHELL -n` on the four P5 scripts |

**P5d, 31 cases**

| Group | Cases | Highlights |
|---|---|---|
| `mt6890-bootctl bootok` | 17 | from A and from B: only that tries byte → `00`, exactly 4 bytes of `misc` change, 1-byte `dd-nand` writes at the right seeks; idempotent; fallback case clears only the running slot; per-copy repair; unknown slot, dry run, `dd-nand` failure, bad magic write nothing |
| init script | 13 | executable, `START=96`; clears tries for A / B; logs; idempotent; rc 0 with unreadable node, no `misc`, erased record, no `/proc/mtd` + cmdline, missing bootctl, `dd-nand` failure; returns immediately with a slow bootctl |
| syntax | 1 | `$TEST_SHELL -n etc/init.d/mt6890-bootok` |

If `shellcheck` is installed, one extra error-level check runs. Run it: see [[Getting-Started]]. Sequences:
[[Diagrams-Sequences]]. Analysis: [[Porting-Analysis]] §7, §8.5.
