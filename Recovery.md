# Recovery

The A/B design means almost every failure is "boot the other slot". This page is the decision table, then the things
that look broken on this device but are not.

## The slot machine

- `misc` (mtd3) holds a 16-byte boot record (4 copies). Each slot has `priority`, `tries`, `successful`. The preloader
  boots the highest-priority slot with tries left, decrementing `tries` on each attempt.
- A fresh write arms the new slot with `tries = 03`. `mt6890-bootok` (runs at boot) does **not** clear it; you do, with
  `mt6890-bootctl confirm`, once you have seen the unit work. Until then, three failed boots fall back to the other slot
  by themselves.
- `mt6890-bootctl status` shows `booted`, `active`, both slots' bytes and `copies_consistent`.

| Situation | Do |
|---|---|
| New slot never comes up (no LAN, no LEDs settle) | Power-cycle it up to three times. The preloader falls back to the previous slot on its own. Then read the next row. |
| Back on the previous slot after a fallback | `mt6890-bootctl status` — the failed slot shows `tries 00`. Re-flash it (the image was probably fine; check the sha you wrote) and arm again. |
| New slot boots but something is wrong | From it: `mt6890-bootctl rollback` (or `set a` / `set b`) then `reboot`. |
| You confirmed too early and the slot is bad | `mt6890-bootctl set <other>; reboot` from a shell, or serial. |
| Stock B still there and you want it back permanently | From the port: `mt6890-bootctl set b; reboot`. From stock after a fallback: `sh dwr2000m-flash.sh revert <your misc-records backup>`. |
| Both slots unbootable | Only the MediaTek download agent (preloader USB mode) can help — and only with the partition dumps the flasher made you take in PHASE 1. This is why they are mandatory. |

Serial console if you need it: `ttyS0`, 921600 8N1.

## Things that look broken but are not

**"Failed to connect to ubus" from everything, `sysupgrade` refuses to run.** ubusd is alive but its socket
`/var/run/ubus/ubus.sock` is gone — `/var/run` is `/tmp/run`, and something ran `rm -rf /tmp/*` (the installer and the
validator do not; a cleanup habit does). procd does not respawn ubusd in this state. Fix without a reboot:

```sh
mkdir -p /var/run/ubus; kill $(pidof ubusd); start-stop-daemon -S -b -x /sbin/ubusd; sleep 3; ubus list | wc -l   # ~70
```

`logread` is empty afterwards (logd lost its buffer). `device-validate.sh`'s `CORE-00` tests exactly this.

**`opkg update` shows 5 signatures instead of 6.** The port's core feed URL carries the release tag; if you are running
an image whose release is not published yet (you built it yourself), the 6th feed 404s by design. Published releases
show 6.

**The LuCI page is stale after a flash (missing fields on the wireless page, old menus).** Should not happen since
v3.2.3 (cache-buster fixed); if it does, a plain reload fixes it — the Argon theme now keys `luci.js?v=` on the opkg
status mtime.

**SQM "running" but no shaping.** Check `uci get sqm.@queue[0].interface` — it must be the cellular device
(`ccmniN`, the `l3_device` of `ubus call network.interface.wan status`), which the hotplug sets at every `wan` ifup.
Enable the queue in LuCI; `tc -s qdisc show dev ccmniN` then shows fq_codel with growing counters.

**OpenVPN static-key tunnels fail with "Cipher BF-CBC not supported".** OpenSSL 3 dropped Blowfish; add
`--cipher AES-256-CBC` (static key) or use TLS mode as every provider `.ovpn` does.

**`ping -I tun0` to the far end fails.** The default firewall INPUT policy is DROP and a bare `tun` is in no zone.
Assign the interface to a zone in LuCI (*Network → Firewall*) — the tunnel itself is up.

**Wi-Fi SSIDs or key are not what you set on stock.** The first install writes no config: the port derives the sticker
SSIDs/key from the device's own NV data at first boot. Set yours in LuCI.

**Cellular registered but no data after a SIM swap.** `ifdown wan; ifup wan` or reboot; check *Status → Cellular* for
the PDP state and `logread | grep mtkmipc`.

## Collecting a report

```sh
head -1 /etc/mt6890_release; mt6890-bootctl status; cat /proc/cmdline
logread | tail -200; dmesg | tail -100
sh /tmp/device-validate.sh 2>&1 | grep -E '^\[(FAIL|SKIP)\]|^RESULT'
```

Scrub serials, IMEI/IMSI/ICCID, APNs, MACs and keys before posting. Open an issue with the result.
