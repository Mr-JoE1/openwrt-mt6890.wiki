# Stock SSH: how the DWR-2000M A3 firmware gates SSH, and how to turn it on

You need SSH on the **stock** firmware once, to flash this port. The facts below come from the stock rootfs
(`/usr/lib/lua/luci/controller/admin/more.lua`, `/etc/rc.d/K01cpe-daemon`) and the reference unit.

## What the switch really is

- The SSH server is dropbear, port 22, always running. What the vendor toggles is **password authentication**:
  `uci get dropbear.@dropbear[0].PasswordAuth` → `on` / `off`.
- `cpe-daemon` sets it to `off` on the first boot after a factory reset (together with telnet and ADB), so a fresh unit
  refuses the password even though port 22 answers.
- Login user is **`admin`** (uid 0, full root) with the **web-UI admin password**. There is no `root` login.
- dropbear only offers an `ssh-rsa` host key. OpenSSH ≥ 8.8 refuses it by default ("no matching host key type found.
  Their offer: ssh-rsa"):

```sh
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa admin@192.168.1.1
```

## Three ways to flip it

### 1. The web UI (hidden in plain sight)

Log in at `http://192.168.1.1`, open **More** (the extra page the D-Link skin adds to LuCI), tab **Service**, tick **SSH**.
The checkbox calls the endpoint below; the UI itself never mentions dropbear.

### 2. The web API from your PC (what the installer does)

The D-Link controller exposes two unauthenticated-looking but session-gated JSON endpoints:

| Endpoint | Does |
|---|---|
| `GET /cgi-bin/luci/admin/more/ssh_get` | `{"ssh_switch":"on"}` or `"off"` |
| `GET /cgi-bin/luci/admin/more/ssh_switch?ssh_switch=on` | `uci set dropbear.@dropbear[0].PasswordAuth=on; uci commit; /etc/init.d/dropbear restart` → `{"status":0}` |

```sh
R=192.168.1.1; J=$(mktemp)
curl -s -c "$J" -d "luci_username=admin&luci_password=YOUR_ADMIN_PASSWORD" "http://$R/cgi-bin/luci/" -o /dev/null   # sets the sysauth cookie
curl -s -b "$J" "http://$R/cgi-bin/luci/admin/more/ssh_get"
curl -s -b "$J" "http://$R/cgi-bin/luci/admin/more/ssh_switch?ssh_switch=on"
rm -f "$J"
```

Sibling switches on the same page, for completeness: `telnet_get` / `telnet_switch?telnet_switch=1` (busybox telnetd,
`stoneoim.system.telnet_switch`), `adb_switch` (USB ADB gadget), `usbtype_get` / `usbtype_set`.

### 3. From a shell you already have

```sh
uci set dropbear.@dropbear[0].PasswordAuth=on; uci commit dropbear; /etc/init.d/dropbear restart
```

## After flashing

On this port the login is `root` (no password until you set one) and dropbear offers modern host keys, so the `ssh-rsa`
options are not needed. Use a separate known-hosts file for the two firmwares or you will get a host-key-changed warning
every time you switch slots: `-o UserKnownHostsFile=~/.ssh/known_hosts_dwr2000m`.

If you keep the stock slot around, turn the switch back **off** in the stock UI when you are done with it — the stock
password is the only thing between the LAN and a root shell.
