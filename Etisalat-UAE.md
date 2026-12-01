# Etisalat / e& DWR-2000M (UAE) — OpenWrt without losing your internet

If your home internet from **Etisalat (now e&)** runs on a **D-Link DWR-2000M**, this port gives you
current **OpenWrt 24.10** on it: real bridge mode, SQM to kill bufferbloat on 5G Home, OpenVPN / WireGuard /
strongSwan, and no vendor telemetry — while the **5G / LTE and Wi-Fi keep working**.

The modem and Wi-Fi radios keep their original vendor firmware. Only the Linux side above them becomes OpenWrt.
And it is **A/B safe**: the flasher writes only the spare slot and switches the boot record last, so the stock
Etisalat firmware is always **one reboot away** if anything goes sideways.

---

## ⚠️ First — is YOUR unit the one this supports?

This port targets one specific unit. **Carrier-branded (e&) units can differ** from the retail model in web UI,
partition layout or bootloader lock. Flashing a unit that does not match can damage the idle slot. Check all three
before you do anything:

1. **Hardware revision = A3.** Look at the sticker on the bottom of the router: it must read
   `DWR-2000M` with hardware revision **`A3`** (often printed as `H/W Ver: A3`).
2. **Chipset = MediaTek MT6890 (Dimensity T750).** If you can log into the stock web UI or SSH, the device
   info / `uname -a` should point at an MT6890 / Dimensity T750 platform on a Linux **4.19.205** kernel.
3. **Partition layout matches.** Once you have SSH on the stock firmware (see [[Stock-SSH]]), run:
   ```
   cat /proc/mtd
   uname -a
   ```
   and compare against the layout documented in [[Porting-Analysis]].

> **If any of these do not match — STOP. Do not flash.**
> Open an issue at https://github.com/Mr-JoE1/openwrt-mt6890/issues with your `/proc/mtd` and `uname -a` output,
> and note it is an **e& / Etisalat** unit. It is worth adding support for your variant safely rather than
> bricking a slot. A mismatch is not a failure — it is just a different SKU that needs a look first.

---

## What UAE / Etisalat users get out of it

- **Bridge mode / IP passthrough that actually works** — put your own router or firewall behind the e& box.
- **SQM (bufferbloat control) on the cellular WAN** — noticeably lower lag on e& 5G Home under load.
- **VPN built in** — OpenVPN, WireGuard and strongSwan, configured from LuCI.
- **DoH / encrypted DNS** and the full OpenWrt package catalog via `opkg`.
- **No vendor telemetry**, and security updates you control instead of waiting on a vendor who moved on.
- **102 automated on-device checks** (99 passed / 0 failed / 3 skipped) so "it works" is a reproducible result.

---

## Install

Once you have confirmed your unit matches, from a PC on the router's LAN (Linux / macOS / WSL):

```
curl -fsSL https://mr-joe1.github.io/openwrt-mt6890/install.sh | sh
```

Full first-install, first-boot and recovery steps: **[[Installing]]** · enabling SSH on the stock firmware:
**[[Stock-SSH]]** · going back to stock if you need to: **[[Recovery]]**.

Video walkthrough: https://www.youtube.com/watch?v=UjxqD_XZX-8

---

## Notes for the UAE context

- This is a **community port**, not affiliated with Etisalat, e&, D-Link or MediaTek. Use it on hardware you own.
- It does **not** touch or redistribute any carrier configuration — your APN / SIM provisioning is untouched,
  and no Etisalat network settings are published here. You bring your own vendor firmware dump from your own unit.
- Your line still terminates on Etisalat's network exactly as before; only the router's software stack changes.

Questions, or you have an e&-branded variant that differs? Open an issue — or the
[OpenWrt forum thread](https://forum.openwrt.org/t/device-support-d-link-dwr-2000m-a3-mediatek-mt6890-dimensity-t750-openwrt-24-10-with-the-stock-kernel/255914).
