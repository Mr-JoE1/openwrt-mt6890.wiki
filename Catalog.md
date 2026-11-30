# Catalog: what is in the image, what installs later, what the kernel cannot do

Rule for this port: a package is in the image only if the vendor kernel **provably** supports it, and it is kept only if
`device-validate.sh` exercises it on the router. Nothing is shipped that reports green while doing nothing.

## How "provably" is decided

The kernel is the stock 4.19.205 binary. `scripts/kmod-provides.py` reads the device's `/proc/config.gz` (6,084
options) and the 136 shipped `.ko` files, matches them against OpenWrt's 968 `KernelPackage` definitions and emits
`target/linux/mt6890/kmod-provides.txt`: **145** `kmod-*` names the kernel satisfies. The `vendor-kernel-4.19.205`
package carries them as `Provides:`, so opkg dependency resolution is honest. `--explain <kmod>` prints the reason.

## In the image (v3.2.3, 250 packages)

| Group | Packages | Runs on |
|---|---|---|
| Platform | `mt6890-mtkmipc` (cellular proto), `mt6890-mtkwifi` (`mt_wifi` handler + LuCI shim), `mt6890-sysupgrade` (A/B, bootctl, bootok, migration), `mt6890-leds`, `mt6890-sqm-scripts` | — |
| LuCI | luci (ucode), luci-theme-argon, luci-ssl-openssl (HTTPS, px5g), luci-app-commands | uhttpd |
| VPN | openvpn-openssl + luci-app-openvpn; strongswan + swanctl + charon + 19 plugins (vici, openssl, kernel-netlink, x509, eap-mschapv2, curve25519, …) + luci-app-strongswan-swanctl; xl2tpd | built-in TUN, XFRM/ESP/AH, PPPoL2TP |
| Shaping / failover | sqm-scripts (fq_codel, simple.qos; queue follows `ccmniN`) + luci-app-sqm; mwan3 + luci-app-mwan3 | sch_fq_codel, sch_htb, ifb, iptables mark/conntrack |
| DNS / privacy | https-dns-proxy + LuCI; adblock + LuCI | — |
| Services | acme + LuCI; ttyd + LuCI; watchcat + LuCI; vnstat2 + LuCI; openssh-sftp-server | — |
| Diagnostics | nmap, tcpdump-mini, iperf3, mtr, socat, bind-dig, ethtool, ip-full, tc-full, ipset, iptables-mod-{conntrack-extra,filter,ipopt,nat-extra} | ip_set, xt_* in the kernel |
| Firewall | fw3 + iptables-legacy (the kernel has no nftables) | — |

## Installable later with `opkg` (official 24.10 `aarch64_cortex-a53` feeds, same ABI)

tailscale, zerotier (userspace, no kernel need) · tor · python3-light / python3 · nmap-full · luci-app-* for any of the
above · wireguard-tools **only** for a userspace implementation (see below).

```sh
opkg update && opkg install tailscale
```

## Proven absent in the kernel — not shipped, not faked

| Wanted | Why not | Alternative |
|---|---|---|
| WireGuard (in-kernel) | no `wireguard.ko`, kernel 4.19 predates the built-in | `wireguard-go` is not packaged for 24.10; use OpenVPN / IKEv2, or tailscale (userspace) |
| nftables / fw4, `pbr`, banIP | `NF_TABLES` not built | fw3 + iptables; policy routing via mwan3 rules |
| `sched-cake` | no `sch_cake.ko` | SQM with fq_codel (`simple.qos`) |
| strongSwan `updown` / route-based policy | no `xt_policy` | swanctl with kernel-netlink, firewall zones on the XFRM interface |
| `xt_TPROXY`, `xt_NFLOG` | not built | — |
| VXLAN, 802.1Q (`8021q.ko`) | not built | no VLAN tagging on the switch ports |
| usb-serial, cdc-acm | not built | the USB AT port ([#9](https://github.com/Mr-JoE1/openwrt-mt6890/issues/9)) is gadget-side only |
| nl80211 / `iw` / `hostapd` | proprietary `mt_wifi`, no cfg80211 | the `mtwifi` handler + `iwinfo` |
| procd jails / seccomp | no namespaces / seccomp in the kernel | — |

## Where the numbers come from

`docs/NOTES-v3.2.3.md` (K1, K2, K3 entries) and `build/stock-kernel/config.txt` in the engineering notes; the device
run in [[Validating]].
