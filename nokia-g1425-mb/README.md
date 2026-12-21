# Nokia G-1425-MB

English · [简体中文](README.zh-CN.md)

The Nokia G-1425-MB is a China Mobile GPON smart home gateway ("Smart Home Gateway Type 2") manufactured by Nokia Shanghai Bell and based on the EcoNet/Airoha EN7528HU. The stock system runs Linux 3.18.21 (version string `NG1426V06t01`) with EcoNet bootbase plus an embedded LZMA bootram and a dual-bank HDR3 firmware layout.

This device has been ported to OpenWrt / ImmortalWrt 25.12 (Linux 6.12) with a single-A layout. Routing/AP, dual-band Wi-Fi, USB, FXS VoIP, LEDs/buttons and sysupgrade work. GPON is only validated in RX-only mode; **laser/TX is disabled by default and no live OLT registration was performed**.

> Note: the same-family G-1425G-B is a different board. Its partition map, image format and installer are not compatible; this document applies only to `3FE 49990 AAAA` / `G-1425-MB`.

## Hardware

| Specification | Description |
| --- | --- |
| Model | Nokia G-1425-MB |
| Brand / manufacturer | China Mobile / Nokia Shanghai Bell |
| Mainboard PCB | `3FE 49990 AAAA`, silkscreen `G-1425-MB`, `2022-03-11` |
| SoC | EcoNet/Airoha EN7528HU / MIPS 1004Kc V2.15 / 2 cores, 4 VPEs / 900 MHz / integrated GPON MAC, MT7530-class GbE switch, QDMA/PPE |
| DRAM | Micron MT41K256M16TW / DDR3L / 4 Gb ×16 / 512 MiB |
| SPI NAND | Micron MT29F2G01ABAGD / 256 MiB SLC / 2 KiB page / 128 B physical OOB / 128 KiB erase block / BMT pool 143 |
| 2.4 GHz Wi-Fi | MediaTek MT7592N / 2×2 802.11n / PCIe (probes as MT7603E, PCI `14c3:7603`, EEPROM chip ID `0x7592`) |
| 5 GHz Wi-Fi | MediaTek MT7613BEN / 2×2 802.11ac / PCIe (handled as MT7663, PCI `14c3:7663`, `mt7615` driver) |
| Optical module | BOSA `GPON1282G` + UX3320S0 at I2C `0x51`; `TX_DISABLE` = GPIO16, `TX_POWER_ENABLE` = GPIO21; laser calibration in the `bosa` partition |
| Ethernet | 4×GE RJ45, EN7528 internal GPHYs + MT7530-class switch (DSA) |
| FXS SLIC | MaxLinear PEF32001VSV12 (DUSLIC-xS / IBB12) via EN7528 PCM1 + CSI SPI, RJ11 port |
| USB | EN7528 xHCI + USB PHY; two external USB 2.0 ports (`usb1-port1` / `usb1-port2`) |
| Power | 12 V / 1.5 A DC |

The stock hcfg maps both external ports to xHCI `usb1` (USB 2.0, 480 Mbps); `usb2` is a USB 3.1 root hub not routed to the external connectors.

## Interfaces

| Interface | Description |
| --- | --- |
| Power | DC 12 V ×1 |
| Ethernet | 4×GE RJ45; LAN1–LAN3 are LAN, LAN4 is used as WAN (DHCP) in the default OpenWrt configuration |
| Fiber | 1×GPON (BOSA); laser/TX is disabled in OpenWrt by default |
| Phone | 1×RJ11 FXS |
| USB | 2×USB 2.0 Type-A |
| Wi-Fi | 2.4 GHz 2×2 802.11n + 5 GHz 2×2 802.11ac |
| Buttons | Reset / WLAN / WPS / LED master switch |
| LEDs | Power / PON / optical signal / Internet / VoIP / WPS / USB1 / USB2 / LAN1–LAN4 / 2.4G / 5G |

There is no dedicated VBUS control GPIO in the stock hcfg; OpenWrt describes USB power with always-on 5 V and 3.3 V fixed regulators.

## LEDs and buttons

GPIO assignments come from the stock `/usr/hwconfig/G1425MB/hcfg.conf`, `led.conf` and `tcledctrl.ko` reverse engineering.

| LED class | Function | GPIO / source | OpenWrt behavior |
| --- | --- | --- | --- |
| `green:power` | Power | GPIO8, active low | Steady on |
| `green:led-enable` | LED master enable | GPIO9, active low | 1 = all on, 0 = all off |
| `green:pon` | PON | GPIO6, active low | Original trigger preserved |
| `green:optlink` | Optical signal/LOS | GPIO7, active low | Original trigger preserved |
| `green:inet` | Internet | GPIO4, active low | Original trigger preserved; UCI `dev` may be changed to `wan1` |
| `green:voip` | VoIP | GPIO1, active low | Original trigger preserved |
| `green:wps` | WPS | GPIO29, active low | Original trigger preserved |
| `green:usb1` / `usb2` | USB1 / USB2 | GPIO28 / GPIO23, active low | Original trigger preserved |
| `green:lan1` / `lan2` / `lan3` | LAN1–LAN3 | GPIO31 / 33 / 35, active low | Link-only, no traffic blink |
| `green:lan4` | LAN4 (WAN) | GPIO37, active low | `wan1` link-only, no traffic blink |
| `mt76-phy0` | 2.4G | MediaTek MT7603/mt76 | `trigger=none`, `brightness=0`, steady on |
| `mt76-phy1` | 5G | MT7613 LED1 / MCU command | `trigger=none`, `brightness=0`, steady on |

| Button | GPIO | Linux key | OpenWrt behavior |
| --- | ---: | --- | --- |
| Reset | GPIO0 | `KEY_RESTART` | base-files default logic |
| WLAN | GPIO32 | `KEY_WLAN` | `wlan` script: AP down/up |
| WPS | GPIO30 | `KEY_WPS_BUTTON` | base-files `/etc/rc.button/wps`, no extra logic |
| LED switch | GPIO34 | `KEY_LIGHTS_TOGGLE` | `g1425mb-leds toggle`: all off/restore; state in `/var/run`, defaults to on after reboot |

Board-specific LED notes:

- **LAN LEDs**: after reset EN7528 muxes GPIO31/33/35/37 to the switch LAN LED function, so writing `gpio-leds` brightness alone does not change the physical LEDs. `pinctrl-en7528` adds a GPIO request callback that clears the matching `GPIO_LANx_LEDy_MODE` bits in SCU `0x1fa2015c` when GPIO30–37 are requested, switching the pads back to GPIO.
- **5G LED**: it is not on an EN7528 GPIO and is not controlled by the normal `mt76-phy1` register path; it is driven by the MT7613 firmware LED1 MCU command. `999-mt7615-5g-led-mcu.patch` in `package/kernel/mt76` sends `mt76_mcu_send_msg(&dev->mt76, 0x17ed, req, 8, false)` with `{ led_idx=1, enhance=0x02000002 / 0x01000000 }` for steady on/off.
- **LED helper**: `g1425mb-leds` provides `on|off|toggle|status|restore|wifi-wait`. `wifi-wait` waits in the background for the `mt76-phy0/1` LED class devices before setting them steady-on, avoiding the boot-order issue where the Wi-Fi LEDs keep blinking.

## Debug UART

- **Location**: 3-pad header **J431** near the SoC.
- **Parameters**: `115200 8N1`, 3.3 V TTL, no flow control.
- **Kernel console**: `ttyS0`, `console=ttyS0,115200`.
- **Pin order**: GND/TX/RX must be confirmed with a multimeter or board photos; always connect GND first.

The UART outputs from bootbase through Linux. During boot it prints `Press enter in 3 secs to enter boot command mode`; pressing Enter enters the bootbase command mode.

## Boot and image format

- **Bootloader**: not U-Boot, but EcoNet **bootbase v1.1** (2022-11-23 build) plus an embedded LZMA bootram. The normal tclinux boot path checks only the HDR3 magic, length and CRC32; it does not verify RSA/HMAC signatures, and the bootloader does not need to be flashed.
- **HDR3 format**: 0x100-byte header, reflected CRC32 at offset `0x0c` (init `0xffffffff`, no final XOR) over `total_len - 0x100` bytes; `kernel_len@0x50`, `rootfs_len@0x54`.
- **CRC separated from writable UBI**: OpenWrt uses a kernel-only HDR3 in `kernel_a`, with `ubi_a` placed outside the CRC range. Putting writable UBI inside the HDR3 `total` would break the CRC on the next boot once `rootfs_data` is modified.
- **Boot flag**: `mtd8` (flag) and `mtd9` (flagback), 0x40000 bytes each; the first 20 bytes are `active / curimg / startok / count / reserved` (5×u32, no checksum). The final single-A value is `active=0, curimg=0, startok=1, count=14`; `g1425mb-boot-ok` keeps `startok=1` for slot A on every boot.
- **Memory map**: the 512 MiB is split into `0x00002000..0x1affdfff` (~432 MiB) and `0x9c000000..0x9fffffff` (64 MiB); `0x1b000000..0x1fffffff` is not normal RAM.

### Stock partitions (17 MTD partitions)

| Offset | Name | Size |
| ---: | --- | ---: |
| `0x0000000` | bootloader | 256 KiB |
| `0x0040000` | romfile | 256 KiB |
| `0x0080000` | kernel (A) | 2.25 MiB |
| `0x02c0000` | rootfs (A) | 26.125 MiB |
| `0x2300000` | kernel_slave (B) | 2.25 MiB |
| `0x2540000` | rootfs_slave (B) | 26.125 MiB |
| `0x4580000` | bosa | 256 KiB |
| `0x45c0000` | ri | 256 KiB |
| `0x4600000` | flag | 256 KiB |
| `0x4640000` | flagback | 256 KiB |
| `0x4680000` | config | 10 MiB |
| `0x5080000` | data | 128 MiB |
| `0xd080000` | oopsfs | 6 MiB |
| `0xd680000` | log | 10 MiB |
| `0x0080000..0x2300000` | nsb_master (composite view) | 34.5 MiB |
| `0x2300000..0x4580000` | nsb_slave (composite view) | 34.5 MiB |
| `0x0000000..0xeb00000` | all_flash (linear view) | 235 MiB |

`0xeb00000..0xee20000` is a reserved gap; `0xee20000..0x10000000` holds BBT/BMT/reserve (143 blocks; live BBT at block 1905, BMT at block 2047). `bosa`, `ri`, `config`, `flag`/`flagback`, `wifi_cal` and BMT/BBT contain per-unit or critical data and are never erased by normal upgrades.

### OpenWrt single-A layout (current)

| Offset | Name | Size | Notes |
| ---: | --- | ---: | --- |
| `0x0000000` | bootloader | 256 KiB | stock, preserved |
| `0x0040000` | romfile | 256 KiB | stock, preserved |
| `0x0080000` | kernel_a | 4.125 MiB | kernel-only HDR3 (4 MiB limit + 128 KiB guard) |
| `0x04a0000` | ubi_a | 58.75 MiB | `rootfs` squashfs + `rootfs_data` UBIFS |
| `0x03f60000` | wifi_cal | 128 KiB | 2.4G EEPROM @0x0, 5G EEPROM @0x400 |
| `0x03f80000` | reserved1 | 6 MiB | stock reserved, read-only |
| `0x04580000` | bosa | 256 KiB | stock optical calibration |
| `0x045c0000` | ri | 256 KiB | per-unit MAC/serial identity |
| `0x04600000` | flag | 256 KiB | boot flag |
| `0x04640000` | flagback | 256 KiB | boot flag backup |
| `0x04680000` | config | 10 MiB | stock config backup/preserved |
| `0x05080000` | openwrt_data | 154.5 MiB | `/data` UBIFS, 1236 PEBs |
| `0x0eb00000..0x10000000` | BMT/BBT reserve | 21 MiB | never written |

Inside `ubi_a`, default `rootfs` is 44 LEBs (5.33 MiB) and `rootfs_data` is 397 LEBs (48.07 MiB), giving about 36–40 MiB free in the overlay. `/data` mounts from `/dev/ubi1_0` with about 128–133 MiB free. On the first boot after migrating from the stock web UI, `openwrt_data` is empty and `/etc/init.d/openwrt_data` runs `ubiformat`, `ubimkvol` and mounts `/data` automatically (`ubiformat` output must be silenced; its progress lines otherwise fill the procd pipe and hang first boot).

## OpenWrt / ImmortalWrt support

The validated platform is **ImmortalWrt 25.12 (Linux 6.12.103) single-A**. Sources are in local forks:

| Repository / branch | Kernel | Status |
| --- | --- | --- |
| [alkaid-ops/immortalwrt `g1425mb/immortalwrt-25.12`](https://github.com/alkaid-ops/immortalwrt/tree/g1425mb/immortalwrt-25.12) | 6.12 | Built and validated on this unit (currently running) |
| [alkaid-ops/openwrt `g1425mb/openwrt-main`](https://github.com/alkaid-ops/openwrt/tree/g1425mb/openwrt-main) | 6.18 | Source synced; not rebuilt/flashed for validation yet |
| [alkaid-ops/openwrt `g1425mb/openwrt-25.12`](https://github.com/alkaid-ops/openwrt/tree/g1425mb/openwrt-25.12) | 6.12 | Source synced; not rebuilt/flashed for validation yet |

Target is `econet/en7528`, device profile `nokia_g1425-mb-single-a`, DTS `en7528_nokia_g1425-mb-single-a.dts`, with `compatible = "nokia,g1425-mb-persistent", "econet,en7528"` (shared board_name for sysupgrade compatibility). The 6.12 and 6.18 trees carry essentially the same patches and packages.

### Drivers

| Component | Chip / hardware | Driver | Status |
| --- | --- | --- | --- |
| Ethernet | EN7528 GMAC + QDMA/PPE | `econet-eth` + `kmod-econet-eth` | Enabled, LAN works |
| Switch | EN7528 internal MT7530-class GbE | `mt7530-mmio` (DSA) | Probes correctly after SCU soft-reset fix |
| SPI NAND | Micron MT29F2G01 | `spi-nand` + `econet,bmt` + UBI/UBIFS | Works, BMT 7%/143/250 |
| 2.4 GHz Wi-Fi | MT7592N (MT7603E) | `mt7603e` / mt76 | ✅ open-source driver, per-unit EEPROM required |
| 5 GHz Wi-Fi | MT7613BEN (MT7663) | `mt7615e` / mt76 | ✅ open-source driver, per-unit EEPROM required |
| Wi-Fi LED | MT7613 LED1 | mt76 custom MCU patch | ✅ `0x17ed` LED command |
| USB | EN7528 xHCI | `xhci-mtk` + `phy-en7528-usb` | ✅ two external USB 2.0 ports, power and root hubs |
| FXS | PEF32001VSV12 | `en75xx-pcm` / `en75xx-slic-dxs` / `en75xx-dxs-fxs` | ✅ line/voice/FXS works |
| VoIP userspace | — | Asterisk + `asterisk-chan-en75xx` | ✅ local loopback extension works, no external trunk |
| GPON optical module | UX3320S0 | `i2c-en7528-sif` + `optical_frontend` + `ux3320` | ✅ P1 read-only identify/diagnostics |
| GPON PHY/MAC | EN7528 PON | `phy-en7528-xpon` + `gpon-rxmon` | ✅ P2 RX-only; P3 TX disabled by default |
| LEDs/buttons | GPIO | `gpio-leds`, `gpio-keys`, `gpio-button-hotplug`, `pinctrl-en7528` | ✅ |
| Watchdog | Airoha EN7581/EN7528 WDT | `airoha_wdt` | ✅ procd timeout clamped to 15 s |

### Key board-level fixes

- **EN7528 switch reset**: the 6.12 backport used the EN7581 SCU reset-controller offsets `0x00/0x04`, while the EN7523/EN7528 reset banks are at `0x1fb00830/0x1fb00834`. Patch `108-net-dsa-mt7530-add-en7528-switch.patch` soft-resets the switch in `mt7988_setup()` for `ID_EN7528` by writing `SYS_CTRL_SW_RST | REG_RST` (`0x3`) to `MT7530_SYS_CTRL` (`0x1fb5f000`) before normal setup. Without it, a leftover FDB-busy state after bootbase can cause `mt7530-mmio ... reset timeout`.
- **LAN LED pinctrl**: clears the matching `GPIO_LANx_LEDy_MODE` bits in `SCU 0x1fa2015c` to switch GPIO31/33/35/37 from the switch LED function back to GPIO.
- **5G LED**: requires the custom mt76 MCU patch described above; the normal `mt76-phy1` register path cannot light it.
- **Wi-Fi calibration**: per-unit calibration lives in the stock `config` UBI at `/configs/mtk7592/RT30xxEEPROM.bin` (512 B) and `/configs/mtk7612/RT30xxEEPROM.bin` (1536 B). The installer or `g1425mb-wifi` preinit combines them into the 128 KiB `wifi_cal` partition (2.4G at offset 0, 5G at offset 0x400), read by mt76 via `mediatek,mtd-eeprom`. Measured after calibration: 2.4G 17 dBm (within the CN 20 dBm cap), 5G 23 dBm.
- **USB power**: no VBUS GPIO in the stock hcfg; the DTS uses always-on `usb-vbus` 5.0 V and `usb-vusb33` 3.3 V fixed regulators to avoid xHCI supply warnings.
- **procd watchdog**: the EN7528 WDT counts at half the SCU bus clock with a hardware maximum of about 17.2 s; procd's default 30 s was clamped, now set to 15 s.
- **hostapd jail permissions**: `/usr/share/hostap/*.uc`, `/etc/hosts` and `/etc/ethers` must be 0644 in the image, otherwise hostapd jail fails with Permission denied.
- **Default login/Wi-Fi**: following OpenWrt conventions, the image root password is empty (`/etc/shadow` `root:::`), and LuCI first login sets a password. Default APs are open (`G1425MB-2G` / `G1425MB-5G`, `encryption 'none'`); enable WPA2/3 for deployment.

### Peripheral status

- ✅ Works
- 🟡 Partial / limited validation
- ⬜ Not implemented / disabled

| Peripheral | Status | Notes |
| --- | --- | --- |
| CPU / 512 MiB RAM | ✅ | Both memory banks work, HighMem enabled |
| SPI NAND / UBIFS / BMT | ✅ | BMT 7%/143/250; `rootfs_data` and `/data` writable |
| 4×GE ports (DSA) | ✅ | LAN1–3 + LAN4/WAN; mt7530-mmio probes without reset timeout |
| 2.4 GHz Wi-Fi | ✅ | MT7603E, per-unit calibration, open AP by default, 2.4G LED steady on |
| 5 GHz Wi-Fi | ✅ | MT7663/mt7615e, per-unit calibration, open AP by default, 5G LED steady on via MCU |
| LAN LEDs | ✅ | LAN1–3 link-only, LAN4/WAN link; off when unplugged |
| LED master switch/button | ✅ | `lights_toggle` all off/restore; defaults to on after reboot |
| WLAN button | ✅ | AP down/up/txpower restore verified |
| Reset / WPS buttons | 🟡 | Reset uses base-files default; WPS only has the base-files script, no dedicated logic |
| USB 2.0 ×2 | ✅ | Controller, both ports, 5 V/3.3 V rails and usb-storage work; no physical U-disk enumeration test yet |
| FXS phone port | ✅ | PEF32001, DXS FW `0x2010300`, BBD IBB12, hook/ring/PCM work |
| Asterisk (FXS VoIP) | ✅ | Local dialplan 600 Echo loopback passed; no external SIP trunk/registration configured |
| LuCI / uhttpd / SSH | ✅ | HTTP/HTTPS login page works; dropbear listens on 22; empty-password SSH works |
| sysupgrade | ✅ | Single-A `platform.sh` layout detection/verification works; `sysupgrade -T` passes; keep-config upgrade preserves `/data` |
| `/data` partition | ✅ | 154.5 MiB UBI mounted at `/dev/ubi1_0`; data persists across cold boot |
| GPON optical P1 | ✅ | UX3320S0 at I2C0 100 kHz; BOSA 0x800 double CRC check passes |
| GPON RX-only P2 | ✅ | EN7528 PON PHY/rxmon bound, laser off, `sync=0` (no fiber/OLT during test) |
| GPON TX / OLT registration | 🟡 | P3 code is in the image but `g1425mb-fibre.main.enabled=0`; not armed, laser stays off |
| OMCI | 🟡 | `g1425mb-omci` package is present but disabled by default; does not create POTS UNI |

### Firmware artifacts (2026-12-21, ImmortalWrt 25.12)

```text
kernel.bin      3,432,138 B  sha256 a9b31235b5871481430c2c390bdc9d22409fe32a1774dfa9760cfaef2d8c607f
sysupgrade.bin 13,721,917 B  sha256 3857a64ede13da4f4c71a6b9c8467fcb1c45fb9ff8a89ec07075be951d27df03
slot_a_install 15,859,712 B  sha256 712880ae4275ae45c97eadb88a36ca9bbbb6966068b8d2ccbfcc6aade71096ac
ubi.bin        11,534,336 B  sha256 0bf7ed8a6c165b950eb91a2b0ef6c972691681738ffcf63e4bc71a8729cdb341
```

## Flashing and recovery

### Stock web upgrade intermediate package (no disassembly/UART)

A stock-A web UI path to OpenWrt single-A was implemented and validated:

- Build an HDR3 intermediate package containing the original OpenWrt `slot_a_install.bin`, `upgrade_tool.tar.lzma` (`script.sh`, static MIPS helper `g1425mb-stock-flash`, `hdr.bin`, `flag-full.bin`, `meta.env`) and a trailing `image_info.txt`.
- The stock `libupgrade.so` only verifies HDR3/sub-block CRCs (no crypto signature) and then runs `script.sh` as root.
- Before erasing anything, the static helper reads `/configs` 2.4G/5G EEPROMs into `wifi_cal`, restores the original OpenWrt HDR3 header, erases/writes `mtd14`/`mtd15`, writes `wifi_cal`, updates `flag`/`flagback`, erases the `openwrt_data` region and calls `reboot()` directly. The helper must be statically linked and live in tmpfs because the stock rootfs is erased during the operation.
- Upload via the stock web `/mobile_up.cgi`: RSA-encrypted login yields `sid`/`lsid`, then fetch `csrf_token` and send a multipart POST with the `csrf_token` field before the file field.
- Result: the device rebooted into OpenWrt, `mt7530-mmio` probed without reset timeout, `/data` was created/mounted automatically, and Wi-Fi/LED/USB/FXS all worked.
- Validated package: 15,885,563 B, sha256 `e2d33636ad5d8b3e75afccb894e236111538a9da8410fdb94aae2489150334f6` (tools in the local port workspace `port-nokia-g1425-mb/tools/`).

> Warning: the single-A package overwrites both stock A/B slots and removes the stock fallback. It preserves bootloader, BMT/BBT, `bosa`, `ri`, `config`, `flag`/`flagback` and `wifi_cal`. Keep a full NAND backup and UART recovery path before flashing.

### UART + RAM U-Boot recovery

Single-A has no slot B or stock fallback; if slot A is damaged, the only recovery path is to enter bootbase over UART, load U-Boot into RAM over XMODEM and write `slot_a_install.bin` over TFTP:

1. Connect UART to J431 (115200 8N1), power-cycle via smart plug, press Enter during the 3-second prompt to enter bootbase command mode.
2. Log in to bootbase, run `xmdm 80020000 5cd12`, send the U-Boot binary with `sx` over XMODEM, then `jump 80020000`.
3. In U-Boot set `ipaddr 192.168.31.200`, `serverip 192.168.31.132`, `netmask 255.255.255.0`; the TFTP server runs on `192.168.31.132`.
4. `tftpboot 0x81000000 slot_a_install.bin` → `mtd erase spi-nand0 0x80000 0x3ee0000` → `mtd write spi-nand0 0x81000000 0x80000 0xf20000`.
5. Write `flag`/`flagback` (`0x4600000` / `0x4640000`) with single-A `[0,0,1,14]`, then `reset`.
6. On first boot, the `openwrt_data` init formats `/dev/mtd11` and creates `/data` automatically.

Note: U-Boot TFTP corrupts files larger than 16 MiB (observed: offset 0 overwritten with data from offset `0x1000000`); restoring stock mtd14/mtd15 requires chunks smaller than 16 MiB. The current OpenWrt `slot_a_install.bin` is 15.86 MiB and fits in one file.

## Issues and unimplemented features

- **GPON TX / laser**: P3 `g1425mb-gpon-onu` code is included, but `g1425mb-fibre.main.enabled=0` by default and no dark test/arm was performed. GPIO16 (`TX_DISABLE`) and GPIO21 (`TX_POWER_ENABLE`) are hogged high in the DTS. No live OLT registration or live PLOAM/OMCI validation; with fiber/OLT available, validate separately under the safety procedure.
- **OMCI**: `g1425mb-omci` is disabled by default and does not create a POTS card/UNI; OMCI profile and OLT interoperability are unverified.
- **External SIP**: Asterisk only has a local FXS loopback test (600/601); no carrier SIP trunk/registration is configured and no external SIP calls were made.
- **USB physical test**: xHCI controller, both external ports, power, root hubs and `usb-storage` are verified, but no U-disk/peripheral was inserted during testing; confirm enumeration with a real device.
- **WPS button**: only the base-files default script is present; no dedicated WPS behavior.
- **`green:inet` LED**: UCI `dev` currently points to the logical `wan` interface; can be changed to `wan1` for a stable link trigger.
- **WAN access**: default setup is LAN1–3 plus LAN4 WAN DHCP; access to LuCI/SSH from the WAN side requires firewall rules for the site network.
- **Per-unit stock data**: `bosa`, `ri`, per-unit Wi-Fi EEPROM and DXS firmware (`DXS_FW.bin` / `DXS_BBD_IBB12.bin`) are private/per-unit data and are not distributed in public sources; builds/flashing must extract them from the unit's stock backup.

## References

- [OpenWrt — target/linux/econet](https://github.com/openwrt/openwrt/tree/main/target/linux/econet)
- [OpenWrt forum — OpenWrt support for Zyxel PMG5617GA and EcoNet SoCs (first GPON support)](https://forum.openwrt.org/t/openwrt-support-for-zyxel-pmg5617ga-and-econet-socs-first-gpon-support/144231)
- [dtechterminal/g2425g-openwrt](https://github.com/dtechterminal/g2425g-openwrt) — G-2425G-A (same EN7528) community port; useful for SoC/GPON/FXS ideas, but image format/flags/pins differ and images are not interchangeable
- [udaravima/Nokia-G_1425_G_B_GPON-NAND](https://github.com/udaravima/Nokia-G_1425_G_B_GPON-NAND) — G-1425G-B reverse engineering (G-1425G-B uses HDR2, G-1425-MB uses HDR3)
- [zortald/gpon_openwrt](https://github.com/zortald/gpon_openwrt) / [gpon_openwrt_packages](https://github.com/zortald/gpon_openwrt_packages) — GPON reference
- [pbs05/openwrt-pon-drivers](https://github.com/pbs05/openwrt-pon-drivers) / [openwrt-pon-userspace](https://github.com/pbs05/openwrt-pon-userspace) / [ponwrt](https://github.com/pbs05/ponwrt) — AN758x GPON/UBI design reference
- [Sirherobrine23/airoha_kernel](https://github.com/Sirherobrine23/airoha_kernel) / [airoha_voip](https://github.com/Sirherobrine23/airoha_voip) — Airoha kernel and VoIP reference
- [Linux wireless — MediaTek drivers](https://wireless.docs.kernel.org/en/latest/en/users/drivers/mediatek.html)
- [ChinaDSL — G-1425-MB thread](https://www.chinadsl.net/thread-178123-1-1.html)
- [Nokia G-1425G-B quick reference](https://www.nokia.com/asset/f/212608/)
