# Validating: `scripts/device-validate.sh`

The release gate that runs **on the router**. A release is tagged only when it reports `0 failed` on the final image,
after a cold power cycle. Run it on your unit after flashing; attach its output to any issue.

```sh
cd /tmp && wget https://github.com/Mr-JoE1/openwrt-mt6890/releases/download/v3.2.3/device-validate.sh
sh /tmp/device-validate.sh            # one [PASS]/[FAIL]/[SKIP] line per check, then RESULT
sh /tmp/device-validate.sh -q         # RESULT line only
sh /tmp/device-validate.sh --only VPN # one group
sh /tmp/device-validate.sh --list     # the check ids
```

POSIX sh (BusyBox ash), ~90 s, non-destructive: it only starts services that are installed but stopped, and stops them
again on exit; it creates its own OpenVPN loopback tunnel on `tun8`/`tun9` and tears it down; nothing in `/etc/config`
changes. Exit status is non-zero on any `FAIL`.

## The 102 checks (v3.2.3)

| Group | Count | What it proves |
|---|---|---|
| **CORE** | 16 | `ubus` reachable (`CORE-00`); release stamp; boot slot and tries counters; both radios up, none in `retry_setup_failed`, no `IFNAME_MISSING`; both ESSIDs; Wi-Fi LED; Lua 5.1.5 and `nixio` (the stock Wi-Fi stack's runtime); `libstdc++` 6.0.32 (the modem daemons' runtime); exactly one `mtk_netagent`; the versioned core feed in `distfeeds.conf`; `opkg update` 6 signatures |
| **LUCI** | 40 | a real session (`ubus session login` + token); `luci.js?v=` cache-buster carries the opkg mtime; the wireless page and `hwtype mtwifi`; for each of the 12 apps: menu entry + ACL, view installed, page rendered through the session |
| **VPN** | 11 | OpenVPN binary and a loopback static-key tunnel over `tun` ("Initialization Sequence Completed" on both ends; ping across it is best-effort because INPUT is DROP); charon running and `swanctl --stats`, `ip xfrm` usable; xl2tpd + `/proc/net/pppol2tp` |
| **QOS** | 11 | SQM: queue bound to the cellular WAN device (`uci` interface == `network.interface.wan` `l3_device`), fq_codel + ifb present, counters; mwan3 status; vnstat database |
| **DNS** | 6 | https-dns-proxy listeners on 5053/5054, resolution through them, dnsmasq forwarding, adblock |
| **DIAG** | 14 | nmap, tcpdump, iperf3 loopback throughput, mtr, dig, socat, ethtool, ip/tc full, ipset, conntrack, ttyd on 7681, SFTP subsystem, ACME, HTTPS LuCI on 443 |
| **RES** | 4 | free memory, overlay space, 1-min load (sampled at start, judged only after 10 min uptime), no Oops / segfault / OOM in the kernel log |

## Reading the result

- `[SKIP]` is a check that cannot be judged on this unit right now, with the reason. Expected ones: `CORE-15` when the
  image's release is not published yet; `VPN-ovpn-ping` when INPUT is DROP (the tunnel still initialised); `RES-load`
  inside the first 10 minutes after boot.
- `[FAIL]` lines carry the evidence (the command output) under them. A `FAIL` in **CORE-00** makes the whole LUCI
  group skip: without ubus nothing else can be judged — see [[Recovery]].
- Reference run, v3.2.3 image `fd4006f6…`, slot B after a cold power cycle: **99 passed, 0 failed, 3 skipped**.

## Host-side test

`scripts/tests/device-validate.sh` runs on the PC without a device and asserts the script's structure: every id unique,
groups complete, POSIX-clean (`sh -n`, `dash -n`), no forbidden operations (no `reboot`, `sysupgrade`, `uci commit`,
`rm -rf` outside its own temp dir), cleanup trap present. 66 asserts, part of the pre-release gate.
