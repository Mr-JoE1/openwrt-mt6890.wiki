# Module: `package/mt6890-mtkmipc` (cellular netifd proto)

A netifd shell protocol handler, `proto mtkmipc`, for the MT6890's integrated 5G/LTE modem. It replaces the stock
`/lib/netifd/proto/ql_mipc.sh` and drives the stock vendor CLI `mipc_wan_cli`, which speaks MIPC to the modem over
`/dev/ttyCMIPC*` (built-in CCCI driver) and answers in JSON.

| | |
|---|---|
| Package | `mt6890-mtkmipc` (`SECTION network/proto`, `PKGARCH all`) |
| Depends | `+netifd +jshn +flock +vendor-modem-stack` (the last one provides `mipc_wan_cli`; local-only) |
| Installs | `/lib/netifd/proto/mtkmipc.sh` |
| Tests | `tests/run.sh` + `tests/mock-mipc_wan_cli`: **51 cases** |

The name `mtkmipc` avoids colliding with the stock `ql_mipc`/`mipc` protos, so a stock config can never half-activate
this handler. `board.d/02_network` declares `wan` with `protocol mtkmipc`; the migration script rewrites stock
`ql_mipc` interfaces (see [[Modules-Sysupgrade]]).

## Contract

netifd calls the script as `mtkmipc.sh mtkmipc setup|teardown <interface> '<config json>' '<ifname>'` and probes it
with `dump`. `proto_mtkmipc_init_config` sets `available=1`, `no_device=1` (the device comes from the modem) and
`teardown_on_l3_link_down=1`.

| Function | Behaviour |
|---|---|
| `proto_mtkmipc_setup <iface>` | Resolve options, validate `sim`, optional auto-APN, radio / IA / SIM / network checks, deactivate a stale primary call, `--data_call_act` with retries, write the state file, notify netifd (device, addresses, routes, DNS, `data` block), print a summary on stdout. |
| `proto_mtkmipc_teardown <iface>` | If `/tmp/mtkmipc-<iface>.state` exists: `--data_call_deact <saved cid>`, delete the file. Then `proto_init_update "*" 0` + `proto_send_update`. No state file → no modem call. |
| `proto_mtkmipc_status <iface>` | Print `cid`, `ifname`, `pdn`, `sim`, `state` from the state file, or `state down`. netifd never calls it; use `sh /lib/netifd/proto/mtkmipc.sh mtkmipc status <iface>`. |

Setup's stdout summary: `ifname <ccmniN>`, `metric <n>` (if set), `dns <ip ...>` (if any).

Errors notified to netifd:

| Condition | `proto_notify_error` | Restart blocked |
|---|---|---|
| `sim` not empty/1/2/3 | `INVALID_SIM` | yes |
| radio not `MIPC_NW_RADIO_STATE_ON` | `CFUN_IS_OFF` | no |
| SIM PIN / PUK | `SIM_PIN_LOCKED` / `SIM_PUK_LOCKED` | yes |
| SIM not ready (other status) | `SIM_NOT_INITIALIZED` | no (netifd retries) |
| all `--data_call_act` attempts failed | `CONNECT_FAILED_RETRY_LATER` | yes |
| reply without `cid` or `ifname` | `INVALID_REPLY` (a returned cid is deactivated) | no |

## Options

The stock `ql_mipc` superset plus two new names. **New names win; stock names are used when the new ones are absent.**

| Option | Type | Default | Meaning |
|---|---|---|---|
| `apn` | string | empty → `0` (stock) | carrier APN |
| `auth` | int | `0` | auth type |
| `username` / `password` | string | empty | credentials |
| `iptype` | int | `3` | IP type |
| `roamingtype` | int | `3` | roaming type |
| `iaapn` | string | `apn` | initial-attach APN |
| `iaiptype` | int | `iptype` | IA IP type |
| `iaroamingtype` | int | `roamingtype` | IA roaming type |
| `rattype` | int | `0` | RAT type |
| `plmn` | string | empty | PLMN; auto-APN results for another PLMN are ignored |
| `mtu` | int | `1500` | MTU in the activation request |
| `auto_conf` | int | `1` | fill empty APN fields from the SIM APN database; forced `0` when `pdn > 0` |
| `retry` | int | `2` | number of `--data_call_act` attempts, 3 s apart |
| `bearer_bitmask` | string | `0xfffdffff` | bearer bitmask |
| `iabearer_bitmask` | string | `bearer_bitmask` | IA bearer bitmask |
| `mode` | int | `1` | `1` = route, `2` = bridge (addresses handed to the LAN host by the modem) |
| `vlan` | int | — | **stock alias** of `pdn` |
| `pdn` | int | `vlan`, else `0` | PDN index (**not** 802.1Q): `0` = primary, `> 0` = secondary |
| `sim` | int | empty | `1`/`2`/`3`; validated and recorded only, SIM switching is a modem-level setting |
| `metric` | (netifd default) | — | echoed in the setup summary |

## `mipc_wan_cli` data-call protocol

Every call goes through `mtkmipc_cli_locked`, a subshell that takes `flock -w 120` on `$MTKMIPC_LOCK`
(default `/var/run/mtkmipc.lock`). One modem call at a time across all interfaces; a lock timeout fails that call.

| Step | Invocation | Expectation |
|---|---|---|
| auto-APN (if `auto_conf=1`) | `--apn_provision_by_sim` | JSON `apn auth_type user password protocol iaapn rattype plmn` |
| radio | `--nw_radio_state_get 0` | exactly `Get SW radio state:MIPC_NW_RADIO_STATE_ON` |
| attach APN | `--check_ia <iaapn> <rattype> <iaiptype> <iaroamingtype> <user> <pass> <auth> <iabearer_bitmask>` | output ignored |
| SIM | `--show_sim_status` | `MIPC_SIM_STATUS_COMPLETE_READY` |
| network | `--check_nw_status` | output ignored |
| primary PDN only | `--data_call_deact_apn <apn>` | clears a stale call on this APN |
| activate | `--data_call_act '<json>'`, keys `apn ip_type roaming_type auth_type username password bearer_bitmask mtu mode` | reply `result` = `0` |
| teardown | `--data_call_deact <cid>` | — |

Reply fields consumed from `--data_call_act`:

| Field | Used for |
|---|---|
| `result` | `0` = success, else retry |
| `cid` | state file + netifd `data.cid`; the only CID teardown releases |
| `ifname` | the `ccmniN` device passed to `proto_init_update` |
| `v4_addr`, `v4_mask`, `v4_gw` | IPv4 address (mask default 32) and default route |
| `v6_addr`, `v6_gw`, `v6_prefix` | IPv6 address (/128), default route; prefix in `data` |
| `v4_dns1/2`, `v6_dns1/2` | DNS servers |
| `v4_mtu`, `v6_mtu` | `data` block |
| `clatd`, `odu_addr`, `odu_dhcp_offset` | passed through in `data` |

## CID-tracked teardown

Right after a successful activation, before notifying netifd, setup writes `$MTKMIPC_STATEDIR/mtkmipc-<ifname>.state`
(default `/tmp/mtkmipc-<interface>.state`):

```
interface=wan
cid=3
ifname=ccmni3
pdn=0
sim=1
apn=<carrier APN>
mode=1
v4_addr=...
v6_addr=...
state=up
```

Teardown reads `cid=` from that file and deactivates **only** that CID, then removes the file. Another interface's
PDN is never touched, even if it shares the APN, and a second teardown makes no modem call.

## Stock behaviour intentionally not reproduced

META-mode checks, the IMEI / `mtk_netagent` wait, firewall `mtu_fix` UCI writes, automatic clatd interface creation,
policy routing, bridge fixups, the ULA `ra_default` hack, and re-running `--check_ia` between retries.

## Test matrix (51 cases)

`tests/run.sh` builds a scratch netifd root from the staging `netifd-proto.sh`/`utils.sh` and the host `jshn`, puts
`mock-mipc_wan_cli` (argv logged, canned JSON; `MOCK_MIPC_ACT=ok|fail`, `MOCK_MIPC_CID`, `MOCK_MIPC_SIM`,
`MOCK_MIPC_PROV`) and a `ubus` stub on `PATH`, and runs the proto exactly as netifd does.

| Group | Cases | What is asserted |
|---|---|---|
| dump | 4 | handler name, `pdn`, stock `vlan`, `sim` options |
| setup, primary PDN | 15 | rc 0; `ifname`/`metric`/`dns` lines; radio, `check_ia` and `deact_apn` argv; single-JSON `data_call_act`; no auto-APN when `auto_conf=0`; state file with `cid=3`, `pdn=0`; netifd notify with ifname, IPv4, `data.cid` |
| status | 3 | `cid`, `ifname`, `state up` |
| alias | 7 | `vlan 2` → `pdn=2`; secondary skips `deact_apn` and auto-APN; `iaapn` used for `check_ia`; `ccmni5`; `pdn` wins over `vlan` |
| teardown only that CID | 8 | deact argv = saved cid; state removed; `wan2` state untouched; link-down notify; repeat teardown makes no call; status `down`; `wan2` teardown deacts cid 5 |
| failure + retry | 5 | rc ≠ 0; exactly `retry=2` attempts; no ifname, no state file; `CONNECT_FAILED_RETRY_LATER` |
| PIN lock / invalid sim | 5 | `SIM_PIN_LOCKED`, no data call; `sim 7` rejected before any modem call |
| auto-APN | 3 | provisioning called, APN taken from the SIM DB |
| flock | 1 | lock file created |

Run it: see [[Getting-Started]]. Sequence of a bring-up: [[Diagrams-Sequences]]. Protocol findings:
[[Porting-Analysis]] §8.1–§8.2.
