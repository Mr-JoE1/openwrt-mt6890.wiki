# Sequence diagrams

Four runtime workflows, each traced through the real files in the repository. Component pages:
[[Modules-Mtkmipc]], [[Modules-Sysupgrade]]. System overview: [[Architecture]].

## 1. Cellular data-call bring-up

```mermaid
sequenceDiagram
    participant N as netifd
    participant P as mtkmipc.sh
    participant L as flock /var/run/mtkmipc.lock
    participant C as mipc_wan_cli (stock)
    participant S as /tmp/mtkmipc-wan.state
    N->>P: mtkmipc setup wan '{config json}'
    P->>P: mtkmipc_get_options (pdn from vlan, defaults)
    opt auto_conf=1 and pdn=0
        P->>L: lock
        P->>C: --apn_provision_by_sim
        C-->>P: JSON apn, auth_type, user, ...
    end
    P->>C: --nw_radio_state_get 0 (locked)
    C-->>P: MIPC_NW_RADIO_STATE_ON
    P->>C: --check_ia, --show_sim_status, --check_nw_status
    C-->>P: MIPC_SIM_STATUS_COMPLETE_READY
    P->>C: --data_call_deact_apn (primary PDN only)
    loop up to retry attempts, 3 s apart
        P->>C: --data_call_act '{apn, ip_type, ...}'
        C-->>P: JSON result=0, cid, ifname, v4_*, v6_*
    end
    P->>S: write cid, ifname, pdn, sim, state=up
    P->>N: proto_init_update ccmniN, addresses, routes, dns
    P->>N: proto_send_update wan
    P-->>N: stdout: ifname ccmniN, dns ...
```

Walkthrough (`package/mt6890-mtkmipc/files/lib/netifd/proto/mtkmipc.sh`):

1. netifd runs the proto with the interface's config JSON. `mtkmipc_get_options` resolves the options: `pdn` falls
   back to the stock `vlan`, then `0`. A secondary PDN (`pdn > 0`) forces `auto_conf=0`.
2. `sim` is validated (`INVALID_SIM` otherwise). With `auto_conf=1`, `mtkmipc_apn_provision` fills empty APN fields
   from `--apn_provision_by_sim`, unless the SIM DB reports a different `plmn`.
3. Every CLI call goes through `mtkmipc_cli_locked` (`flock -w 120`). Radio, IA APN, SIM and network are checked; a
   PIN/PUK SIM blocks restarts, a not-ready SIM lets netifd retry.
4. For the primary PDN, a stale call on the same APN is cleared with `--data_call_deact_apn`.
5. `--data_call_act` gets one JSON argument built with `jshn`. The reply is parsed with `json_load`; `result=0` ends
   the loop, otherwise it retries `retry` times and then reports `CONNECT_FAILED_RETRY_LATER`.
6. The state file is written **before** netifd is notified, so teardown can always find the CID. netifd receives
   the `ccmniN` device, addresses, default routes and DNS, plus a `data` block with `cid`, `pdn`, `sim`, `mode`.
   Teardown later sends `--data_call_deact <cid>` for that CID only.

## 2. A/B sysupgrade with fallback

```mermaid
sequenceDiagram
    participant U as sysupgrade
    participant PF as platform.sh
    participant BC as mt6890-bootctl.sh
    participant FL as rootfs_b (mtd42)
    participant MI as misc (mtd3)
    participant PL as preloader (stock)
    U->>PF: platform_check_image IMG
    PF-->>U: OK factory-rootfs UBI image
    U->>PF: platform_pre_upgrade IMG
    PF->>BC: mt6890_slot_booted (ubi.mtd=29 means slot a)
    PF->>PF: target b, write intent file
    U->>PF: platform_do_upgrade IMG (ramfs)
    PF->>FL: mtd erase, mtd write - rootfs_b
    PF->>FL: ubiattach, check rootfs + rootfs_data, store sysupgrade.tgz
    PF->>BC: mt6890_bc_set b
    BC->>MI: dd-nand 8 bytes x4 (B 0f/03/00, A 0e), read back
    U->>U: do_stage2 reboots
    PL->>MI: read record, B has higher priority
    PL->>FL: boot slot B, count a try
    alt slot B boots
        Note over PL,FL: mt6890-bootok clears B tries (sequence 3)
    else slot B fails repeatedly
        PL->>PL: tries threshold reached
        PL->>MI: fall back to slot A
    end
```

Walkthrough (`package/mt6890-sysupgrade/files/lib/upgrade/platform.sh`, `mt6890-bootctl.sh`):

1. `platform_check_image` accepts the factory UBI image if it fits `rootfs_a`, is eraseblock-aligned, has an EC
   header at PEB 1 and both volume names in the layout volume.
2. `platform_pre_upgrade` determines the running slot from `/proc/cmdline` (`ubi.mtd=29` → `rootfs_a` → A), falling
   back to the misc priority only when the cmdline is unusable. The target is the other slot, recorded in
   `/tmp/mt6890-sysupgrade.intent`.
3. `platform_do_upgrade` re-checks the intent, the mtd number, the running root, the misc record and `dd-nand`, then
   erases `rootfs_b` and streams only the used eraseblocks into `mtd write - rootfs_b`.
4. `mt6890_attach_and_config` attaches the new slot with `ubiattach`, requires `rootfs` and `rootfs_data`, and copies
   the config backup into the new `rootfs_data`. If this fails, **misc is not switched** and A stays active.
5. Only then `mt6890_bc_set b` writes B prio `0f`, tries `03`, success `00` and A prio `0e` to all four copies with the
   stock `dd-nand`, and reads each copy back. `do_stage2` reboots.
6. The preloader picks the higher priority. If B never reaches the good-boot marker, its tries counter runs out and
   the preloader falls back to A (threshold unverified on this unit; see [[Flash-Plan]] known unknowns).

## 3. bootok

```mermaid
sequenceDiagram
    participant RC as rc.d (procd boot)
    participant IN as init.d/mt6890-bootok
    participant CLI as /usr/bin/mt6890-bootctl
    participant LIB as mt6890-bootctl.sh
    participant MI as misc (mtd3)
    participant LG as logger
    RC->>IN: start (S96, after S95 done)
    IN-->>RC: return 0 immediately
    IN->>CLI: bootok (background)
    CLI->>LIB: mt6890_slot_booted from ubi.mtd=
    alt running slot unknown
        CLI-->>IN: rc 1, misc not touched
        IN->>LG: bootok skipped (rc=1)
    else running slot B
        CLI->>LIB: mt6890_bc_bootok b
        LIB->>MI: read 4 copies, check magic
        LIB->>MI: dd-nand 1 byte 00 at +13 of each copy
        LIB->>MI: read back, only that byte changed
        CLI-->>IN: bootok: slot b tries=00
        IN->>LG: logger -t mt6890-bootok
    end
```

Walkthrough (`package/mt6890-sysupgrade/files/etc/init.d/mt6890-bootok`, `usr/bin/mt6890-bootctl`):

1. The init script has `START=96`, so it runs after the base boot sequence. `start()` backgrounds the work and returns
   0; a slow or hung flash write can't block boot.
2. `cmd_bootok` requires the running slot to be proven from the cmdline. Unlike `rollback`, it never falls back to
   the misc "active" slot.
3. `mt6890_bc_bootok` validates all four copies, and if any tries byte for that slot is non-zero, writes `00` at
   2061 / 264205 / 526349 / 788493 (B) or 2057 / 264201 / 526345 / 788489 (A) and checks that nothing else changed.
   If all are already `00`, nothing is written.
4. Every outcome is logged and the script always exits 0. `success` is never written.

## 4. First-boot UCI migration

```mermaid
sequenceDiagram
    participant PI as preinit 80_mount_root
    participant UD as /etc/init.d/boot (uci-defaults)
    participant MG as 95-mt6890-uci-migrate
    participant NW as /etc/config/network
    participant UI as vendor UI profile package
    participant WL as /etc/config/wireless
    participant LOG as /etc/mt6890-uci-migrate.log
    PI->>PI: restore sysupgrade.tgz (stock config, if any)
    UD->>MG: run once
    MG->>NW: proto ql_mipc -> mtkmipc, vlan -> pdn
    MG->>NW: drop ifname ccmni, drop mode AUTO, commit
    MG->>LOG: log each change and unused options
    MG->>UI: remove package file, log section names
    MG->>WL: no mtwifi device? move to wireless.stock-migrated
    MG->>WL: copy /rom/etc/config/wireless
    MG->>LOG: note legacy firewall include
    MG-->>UD: exit 0 (script deleted)
```

Walkthrough (`package/mt6890-sysupgrade/files/etc/uci-defaults/95-mt6890-uci-migrate`):

1. preinit restores a config backup into the overlay; `/etc/init.d/boot` then runs the uci-defaults scripts once and
   deletes those that exit 0. `95` runs after base-files' `11_network-migrate-bridges`.
2. `migrate_network` rewrites every `ql_mipc` interface to `mtkmipc`, moves `vlan` to `pdn`, drops the stock
   `ifname 'ccmni'` and an invalid `mode`, keeps all APN-related options, and logs options the proto doesn't use.
3. The vendor UI profile package (stock web UI state) has no 24.10 consumer; its file is removed and its section names
   are logged.
4. `keep_wireless` keeps a wireless config that already has a `mtwifi` device. A restored stock file is moved aside
   and replaced by the `mt6890-mtkwifi` default from `/rom`.
5. `note_firewall` only logs a non-fw4-compatible `/etc/firewall.user` include. The script exits 0.

The full mapping table is in [[Modules-Sysupgrade]].
