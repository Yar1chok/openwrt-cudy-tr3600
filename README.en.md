# OpenWrt for Cudy TR3600 v1

[Русский](README.md) | **English**

OpenWrt 25.12.7 build for the Cudy TR3600 v1 (MT7987B, Wi-Fi 7) with everything
[podkop](https://github.com/itdoginfo/podkop) needs. Official OpenWrt releases do not support this router yet.

![WAN: tested](https://img.shields.io/badge/WAN-tested-brightgreen)
![Wi-Fi 2.4 GHz: tested](https://img.shields.io/badge/Wi--Fi%202.4%20GHz-tested-brightgreen)
![Wi-Fi 5 GHz: tested](https://img.shields.io/badge/Wi--Fi%205%20GHz-tested-brightgreen)
![podkop: tested](https://img.shields.io/badge/podkop-tested-brightgreen)
![USB: untested](https://img.shields.io/badge/USB-untested-lightgrey)

> Tested build: `v25.12.7-1` on a TR3600 v1 (TR3600_EU V1.0). Later builds are not tested on a device yet.
> Hardware revision v1 only. Flash at your own risk.

## What is inside

- OpenWrt from the official repository, pinned to the `v25.12.7` tag
- TR3600 support from [openwrt#25860](https://github.com/openwrt/openwrt/pull/25860)
- WAN fix for 1 Gbit/s links, as in [openwrt#25996](https://github.com/openwrt/openwrt/pull/25996)
- Wi-Fi fix for clients failing to connect after a restart, from [mt76](https://github.com/openwrt/mt76/commit/da2c90d2)
- Fix for slow internet downloads over Wi-Fi (20–60 Mbit/s) from [mt76#1043](https://github.com/openwrt/mt76/issues/1043),
  starting with build 2
- sing-box and the kernel modules podkop needs, WireGuard, LuCI in English and Russian

Podkop itself is not included: install it after flashing.

## Installation

1. Download `Develop_files_for_TR3600.zip` from [Cudy](https://www.cudy.com/cdn/shop/files/Develop_files_for_TR3600.zip)
   and flash the firmware from it in the stock web interface at `192.168.10.1`.
2. Open `http://192.168.1.1` and flash `*-squashfs-sysupgrade.bin` from Releases **without keeping settings**.
3. Connect by cable to the LAN port and open `http://192.168.2.1`, user `root`, no password. Set a password.
   Wi-Fi is off by default.
4. Install podkop by following [its instructions](https://github.com/itdoginfo/podkop).

Check the downloaded file against `sha256sums` before flashing.

### Slow Wi-Fi in build `v25.12.7-1`

This build lacks the slow download fix. Setting the fragmentation threshold on both bands helps without reflashing:

```sh
uci set wireless.radio0.frag=2346
uci set wireless.radio1.frag=2346
uci commit wireless
reboot
```

On the test router the speed went from 18–25 to 65–75 Mbit/s, the limit of that connection. Local transfers reach about 600 Mbit/s.

## Building

The firmware is compiled from the official OpenWrt sources; no third-party builds are used.
Run the **Build firmware** workflow on the Actions tab. Packages are listed in [`config`](config),
source changes are in [`patches`](patches).

## Credits

- Chukun Pan: TR3600 support
- Felix Fietkau: Wi-Fi fixes
- [mt76#1043](https://github.com/openwrt/mt76/issues/1043) contributors: Wi-Fi speed fix
- [OpenWrt](https://github.com/openwrt/openwrt)

This project is not affiliated with Cudy or OpenWrt. License: [GPL-2.0](LICENSE).
