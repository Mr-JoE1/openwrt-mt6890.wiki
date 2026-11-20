# Module: `package/mt6890-mtkwifi` (Wi-Fi netifd handler)

The MT7915 DBDC Wi-Fi (2.4 GHz `ra0` + 5 GHz `rai0` on PCIe) is driven by the proprietary `mt_wifi.ko`, which uses
WEXT/ioctl and has **no cfg80211**. So 24.10's mac80211/nl80211 stack (`wifi-scripts`, `hostapd`, `iw`) can't be
used. This package adds a netifd **wireless handler** of type `mtwifi` that maps `/etc/config/wireless` onto the
stock vendor Wi-Fi stack, the same way the stock firmware configures it.

| | |
|---|---|
| Package | `mt6890-mtkwifi` (`SECTION net`, `PKGARCH all`, "open half": no vendor bytes) |
| Depends | `+netifd +jshn +vendor-mtwifi-fw` (local-only, not published) |
| Conflicts | `wifi-scripts` |
| Installs | `/lib/netifd/wireless/mtwifi.sh`, `/lib/netifd/netifd-wireless.sh`, `/lib/wifi/luci/util.lua`, `/etc/config/wireless` (conffile) |
| Tests | `tests/run.sh` + `tests/mock-datconf` + `tests/mock-wifi`: **72 cases** |

## The stock Lua Wi-Fi framework (`vendor-mtwifi-fw`, described only)

`vendor-mtwifi-fw` is imported locally from the owner's dump and is not published. It carries the stock
X28-lineage stack the handler drives:

* `/etc/wireless/l1profile.dat`: per-card keys `INDEX0=MT7915D`, `INDEX0_profile_path` (one `.dat` per band),
  `INDEX0_main_ifname=ra0;rai0`, `INDEX0_ext_ifname=ra;rai`, …
* per-band `.dat` profiles (`SSID1`, `AuthMode`, `EncrypType`, `WPAPSK1`, `Channel`, `HT_BW`, `VHT_BW`,
  `WirelessMode`, …);
* `datconf` (the `.dat` editor), `/sbin/wifi` (Lua; dispatches `down|up <devname>` to `mt7615e_down/up`),
  `mtkwifi.lua`, `l1dat_parser.lua`, `lib/wifi/mt7615e.lua`, the stock `lua` binary, plus the firmware/EEPROM files.

24.10's `liblua` provides `liblua.so.5.1.5`, the SONAME the stock Lua binary links. Running the stock Lua on 24.10
musl is unverified on hardware.

## `mtwifi.sh`: how netifd drives it

netifd runs every `/lib/netifd/wireless/*.sh` with `'' dump`, then `mtwifi setup|teardown <device> '<json>'` for each
`wifi-device` of `type mtwifi`. The script sources `netifd-wireless.sh` (`init_wireless_driver`, `add_driver mtwifi`).
24.10 moved that helper into `wifi-scripts`, which also ships a ucode `/sbin/wifi` that collides with the stock one,
so this package installs the GPL helper from the in-tree `wifi-scripts` source and declares `CONFLICTS:=wifi-scripts`.

| Hook | Behaviour |
|---|---|
| `drv_mtwifi_init_device_config` | device options `main_ifname`, `country` (plus the generic `band`, `channel`, `htmode`) |
| `drv_mtwifi_init_iface_config` | iface booleans `hidden`, `isolate` (plus `mode`, `ssid`, `encryption`, `key`) |
| `drv_mtwifi_setup` | resolve the radio from `l1profile.dat`; validate; render settings; `datconf -f <dat> set K V` for each; `/sbin/wifi down <devname>`; `/sbin/wifi up <devname>`; `wireless_add_vif` per BSS; `wireless_set_up` |
| `drv_mtwifi_teardown` | `/sbin/wifi down <devname>` only, no profile writes |
| CLI `mtwifi.sh detect` | print `wifi-device`/`wifi-iface` UCI stanzas for every radio in `l1profile.dat` |
| CLI `mtwifi.sh status` | one line per radio: `devname`, `band`, `state` (IFF_UP from `/sys/class/net/<if>/flags`), channel, SSID, auth, profile |

**Radio resolution:** `main_ifname` is matched against `INDEX0_main_ifname`. Token i gives the `.dat` path, the
ext ifname prefix and devname `INDEX0.1.i` (`MT7915D.1.1` = `ra0`, `MT7915D.1.2` = `rai0`). The band comes from the
`.dat`'s `WirelessMode` token 1: `0 1 4 6 7 9 16` → 2g, `18` → 6g, otherwise 5g.

**UCI → `.dat` mapping:**

| UCI | `.dat` key |
|---|---|
| iface `ssid` (BSS j) | `SSIDj` |
| iface `key` | `WPAPSKj` (8–63 chars, or 64 hex); not written for open/OWE |
| iface `encryption` `none` / `psk2` / `psk2+tkip+ccmp`, `psk-mixed` / `sae`, `psk3` / `sae-mixed` / `owe` | `AuthMode` token j `OPEN` / `WPA2PSK` / `WPAPSKWPA2PSK` / `WPA3PSK` / `WPA2PSKWPA3PSK` / `OWE`; `EncrypType` `NONE` / `AES` / `TKIPAES` |
| iface `hidden` / `isolate` | `HideSSID` / `NoForwarding` token j |
| number of `mode ap` ifaces | `BssidNum`; vif 1 = `ra0`/`rai0`, vif j = ext prefix + (j-1) (`ra1`, `rai1`, …) |
| device `channel` N / `auto` | `Channel`=N, `AutoChannelSelect`=0 / `Channel`=0, `AutoChannelSelect`=3 |
| device `htmode` HT20 / HT40 / VHT80 / VHT160 (and HE equivalents) | `HT_BW`/`VHT_BW` 0/0, 1/0, 1/1, 1/2 (no `VHT_BW` on 2g) |
| device `country` | `CountryCode` |
| device `band` | checked against the `.dat` band, never written |

Only `mode ap` is supported; other modes are skipped with a message. Rejected with **nothing applied and the radio
not bounced**: `RADIO_NOT_FOUND`, `IFNAME_MISSING`, `WRONG_BAND`, `INVALID_CHANNEL`, `WRONG_BAND_CHANNEL`
(2g 1–14, 5g 36–177, 6g 1–233), `INVALID_HTMODE`, `WRONG_BAND_HTMODE` (VHT on 2g), `MISSING_SSID`,
`UNSUPPORTED_ENCRYPTION` (WEP/EAP), `INVALID_KEY`, `NO_AP_INTERFACE`.

Paths are overridable for tests: `MTWIFI_L1PROFILE`, `MTWIFI_SYSNET`, `MTWIFI_WIFI`, `MTWIFI_DATCONF`, `NETIFD_MAIN_DIR`.

## `etc/config/wireless` (default, stock shape)

| Section | Settings |
|---|---|
| `wifi-device 'ra0'` | `type mtwifi`, `main_ifname ra0`, `band 2g`, `channel 6`, `htmode HT40`, `disabled 1` |
| `wifi-iface 'default_ra0'` | `device ra0`, `network lan`, `mode ap`, `ssid DWR-2000M`, `encryption psk2`, `key CHANGE-ME-wpa2psk` |
| `wifi-device 'rai0'` | `type mtwifi`, `main_ifname rai0`, `band 5g`, `channel 36`, `htmode VHT80`, `disabled 1` |
| `wifi-iface 'default_rai0'` | `device rai0`, `network lan`, `mode ap`, `ssid DWR-2000M-5G`, `encryption psk2`, `key CHANGE-ME-wpa2psk` |

Radio names are the stock main ifnames; channels follow the stock `.dat` templates. **Both radios ship disabled**, so
the placeholder key never goes on air. Enable after setting your own key:

```sh
uci set wireless.default_ra0.key='<your key>'; uci set wireless.default_rai0.key='<your key>'
uci set wireless.ra0.disabled=0; uci set wireless.rai0.disabled=0
uci commit wireless; wifi reload        # or: ubus call network reload
```

## `lib/wifi/luci/util.lua` (LuCI integration shim)

The stock `l1dat_parser.load_l1_profile()` does `require("luci.util")` inside a metatable `__index` (used only by
commented-out debug prints). The 24.10 image has no LuCI Lua runtime, so without a shim the `require` fails and
`/sbin/wifi` breaks. `/sbin/wifi` puts `/lib/wifi/?.lua` first on `package.path`, so this 12-line module (one function,
`serialize_data`) is visible only to the Wi-Fi stack. `/sbin/wifi` also `dofile()`s every `*.lua` under `/lib/wifi`;
running this file there is harmless. There are no LuCI views for `mtwifi` yet.

## Test matrix (72 cases, mocked `datconf` / `wifi`)

`tests/run.sh` builds a synthetic `l1profile.dat` (same keys/shape as the stock MT7915D one) and two synthetic
`.dat` files, a fake `/sys/class/net/{ra0,rai0}/flags`, and runs the handler under the real `netifd-wireless.sh` and
host `jshn`. `mock-datconf` logs argv and really edits the fake `.dat`; `mock-wifi` logs argv and toggles the IFF_UP
bit (`MT7915D.1.1` → `ra0`, `.1.2` → `rai0`); a `ubus` stub records the netifd notifications.

| Group | Cases | What is asserted |
|---|---|---|
| dump | 3 | driver name `mtwifi`, `main_ifname`, `hidden` |
| detect | 5 | both radios, bands 2g/5g, two `type mtwifi` |
| up 2.4 GHz | 15 | SSID/PSK/channel/AuthMode/EncrypType/HT_BW/CountryCode into `ra0`'s `.dat` only, no `VHT_BW` on 2g, `.dat` really edited, `wifi down` then `up MT7915D.1.1`, vif + `set_up` notified, sysfs up |
| up 5 GHz, two BSS | 14 | `SSID2`, `BssidNum 2`, per-BSS `AuthMode`/`EncrypType`/`HideSSID` lists, `VHT_BW 1`, no `WPAPSK2` for the open BSS, vifs `rai0` + `rai1`, 2.4 GHz profile untouched |
| auto channel | 2 | `AutoChannelSelect 3`, `Channel 0` |
| down | 3 | only `wifi down MT7915D.1.2`, no profile writes, sysfs down |
| status | 2 | canned state lines for both radios |
| wrong-band rejection | 20 | 5 cases (2g on `rai0`, 5g on `ra0`, ch 36 on `ra0`, ch 6 on `rai0`, VHT80 on `ra0`) × rc ≠ 0, error code reported, no `datconf`, no `wifi up` |
| other validation | 4 | short PSK `INVALID_KEY` (no writes), WEP `UNSUPPORTED_ENCRYPTION`, missing netdev `IFNAME_MISSING` |
| shipped UCI | 4 | two `mtwifi` devices, both default SSIDs, `psk2` ×2 |

Run it: see [[Getting-Started]]. Background: [[Porting-Analysis]] §8.4.
