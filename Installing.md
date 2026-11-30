# Installing

Three paths. All of them write **only the idle A/B slot** and switch the boot record last; the slot you are running from
is never touched, so the stock firmware (or the previous release) stays one reboot away.

| You are on | Use | Login on the router |
|---|---|---|
| Stock D-Link firmware | the one-liner below, or the manual first install | `admin` + web-UI password (see [[Stock-SSH]]) |
| An earlier release of this port | `sysupgrade` (section 3) | `root` |

Release assets, per tag, at `https://github.com/Mr-JoE1/openwrt-mt6890/releases`: `img-<tag>.bin` (64 MiB UBI, first
install), `…-squashfs-sysupgrade.tar` (upgrades), `sha256sums.txt`, `dwr2000m-flash.sh`, `device-validate.sh`.

## 1. The one-liner (PC on the router's LAN; Linux, macOS, WSL)

```sh
curl -fsSL https://mr-joe1.github.io/openwrt-mt6890/install.sh | sh
```

What it does, in order — it prints each step and stops at the first failure:

1. **Pre-flight.** Finds the unit (`--router IP` to override `192.168.1.1`), probes SSH with the `ssh-rsa` legacy
   options the stock dropbear needs, detects stock vs. this port (`/etc/mt6890_release`), refuses anything that is not a
   DWR-2000M A3 (`/proc/mtd` must list `rootfs_a`/`rootfs_b`, `dd-nand` must exist on stock).
2. **SSH on stock.** If port 22 refuses the password, it logs into the stock web UI with the admin password you type
   (never stored, never on a command line) and calls `admin/more/ssh_switch?ssh_switch=on` — the same thing the hidden
   *More → Service → SSH* checkbox does. If the web login fails it tells you the manual path and waits.
3. **Download + verify.** Latest release (or `--release vX.Y.Z`) into `~/.cache/openwrt-mt6890/<tag>/`, sha256 checked
   against the release's `sha256sums.txt`. A mismatch stops everything.
4. **Flash.** Stock: streams `dwr2000m-flash.sh` to the router and runs it over an interactive SSH session — backups,
   partition-dump gate, erase, write, read-back compare, boot record switch, in that order; nothing is written before
   you type `FLASH`. This port: `sysupgrade -n` with the image, same gates inside `platform.sh`.
5. **First boot.** Waits for the unit to come back, logs in as `root`, runs `mt6890-bootctl confirm`, prints the
   release banner and what to do next (`passwd`, LuCI URL, sticker SSIDs). `--validate` also runs
   [[Validating|device-validate.sh]].

`--dry-run` does steps 1–3 and prints the commands of 4–5 without running them. `--yes` skips the `FLASH` prompt
(scripted use only).

## 2. Manual first install from stock

Everything the installer does, by hand. Only the differences from the one-liner are spelled out.

```sh
# PC: legacy host-key options for the stock dropbear
alias dwr='ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa -o UserKnownHostsFile=~/.ssh/known_hosts_dwr2000m admin@192.168.1.1'

# fetch + verify on the PC
T=v3.2.3; B=https://github.com/Mr-JoE1/openwrt-mt6890/releases/download/$T
curl -fLO $B/img-$T.bin; curl -fLO $B/sha256sums.txt; curl -fLO $B/dwr2000m-flash.sh
sha256sum -c --ignore-missing sha256sums.txt            # img-vX.Y.Z.bin: OK

# the flasher goes to the router; the image is fetched by the router itself (TLS wget) and sha-gated again there
dwr 'cat > /tmp/dwr2000m-flash.sh' < dwr2000m-flash.sh
dwr -t "sh /tmp/dwr2000m-flash.sh flash $B/img-$T.bin $(cut -d' ' -f1 < <(grep img-$T.bin sha256sums.txt))"
```

`dwr2000m-flash.sh flash` runs in phases and asks before each write: PHASE 0 decodes the boot record and checks the
unit is stock on slot B with slot A idle; PHASE 1 **requires** off-device dumps of `misc`, `rootfs_a`, `rootfs_sig_a`
(it prints the exact `nanddump` lines to run from the PC — do them, they are your way back from a bad LK verdict);
PHASE 2 fetches and sha-gates the image; PHASE 3 erases and writes `rootfs_a`, reads it back and compares; PHASE 4 writes
the A/B record with the stock `dd-nand` to all four copies and reads them back. It never reboots. Then:

```sh
dwr reboot                      # ~90 s
ssh root@192.168.1.1            # the new firmware; no password yet
mt6890-bootctl confirm          # slot a tries -> 00, fallback disarmed
passwd
```

`rehearse` (record-only dress rehearsal) and `status` are the other subcommands; `revert <record.hex>` restores the
original boot record from stock if you ever need to go back by hand ([[Recovery]]).

## 3. Upgrading between releases of this port

```sh
B=https://github.com/Mr-JoE1/openwrt-mt6890/releases/download/v3.2.3
ssh root@192.168.1.1 "cd /tmp && wget $B/img-v3.2.3.bin && wget $B/sha256sums.txt && sha256sum -c --ignore-missing sha256sums.txt && sysupgrade -n /tmp/img-v3.2.3.bin"
```

`sysupgrade` writes the *other* slot, keeps `/etc/config` unless `-n`, arms that slot's tries counter and reboots into
it; the SSH session dropping is the success signal. After it is back: `mt6890-bootctl confirm`. `-n` is recommended on
major catalog changes (the release notes say when); the sticker SSIDs and the cellular APN are re-derived at first boot.

> Once this port runs from slot A, the next `sysupgrade` overwrites slot B — the stock firmware. The stock fallback
> exists only until that first port → port upgrade. Keep the PHASE 1 dumps.

## Verifying what you got

```sh
head -1 /etc/mt6890_release; mt6890-bootctl status | grep -E '^(booted|a_tries|b_tries)'
opkg update 2>&1 | grep -c 'Signature check passed'         # 6
sh /tmp/device-validate.sh -q                               # RESULT: n passed, 0 failed, m skipped
```
