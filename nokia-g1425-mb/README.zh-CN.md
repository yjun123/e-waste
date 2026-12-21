# Nokia G-1425-MB

[English](README.md) · 简体中文

Nokia G-1425-MB 是中国移动定制的 GPON 智能家庭网关（“智能家庭网关 类型二”），由上海诺基亚贝尔股份有限公司制造，基于 EcoNet/Airoha EN7528HU。原厂系统为 Linux 3.18.21（版本串 `NG1426V06t01`），使用 EcoNet bootbase + 内嵌 LZMA bootram，双槽 HDR3 固件。

目前已将其移植到 OpenWrt / ImmortalWrt 25.12（Linux 6.12），使用单 A 布局，路由/AP、双频 Wi-Fi、USB、FXS VoIP、LED/按键和 sysupgrade 可用。GPON 部分只做了 RX-only 验证；**激光/TX 默认关闭，未进行现网 OLT 注册**。

> 注意：同系列的 G-1425G-B 不是同一块板，分区表、镜像格式和安装器均不通用；本文只适用于 `3FE 49990 AAAA` / `G-1425-MB`。

## 硬件

| 规格 | 描述 |
| --- | --- |
| 型号 | Nokia G-1425-MB |
| 品牌 / 制造商 | 中国移动 / 上海诺基亚贝尔股份有限公司 |
| 主板 PCB | `3FE 49990 AAAA`，丝印 `G-1425-MB`、`2022-03-11` |
| SoC | EcoNet/Airoha EN7528HU / MIPS 1004Kc V2.15 / 2 核 4 VPE / 900 MHz / 集成 GPON MAC、MT7530-class GbE switch、QDMA/PPE |
| DRAM | Micron MT41K256M16TW / DDR3L / 4 Gb ×16 / 512 MiB |
| SPI NAND | Micron MT29F2G01ABAGD / 256 MiB SLC / 2 KiB page / 128 B physical OOB / 128 KiB erase block / BMT pool 143 |
| 2.4 GHz Wi-Fi | MediaTek MT7592N / 2×2 802.11n / PCIe（识别为 MT7603E，PCI `14c3:7603`，EEPROM chip ID `0x7592`） |
| 5 GHz Wi-Fi | MediaTek MT7613BEN / 2×2 802.11ac / PCIe（按 MT7663 处理，PCI `14c3:7663`，`mt7615` 驱动） |
| 光模块 | BOSA `GPON1282G` + UX3320S0（I2C 地址 `0x51`）；`TX_DISABLE` = GPIO16，`TX_POWER_ENABLE` = GPIO21；激光校准位于 `bosa` 分区 |
| 以太网 | 4×GE RJ45，EN7528 内部 GPHY + MT7530-class switch（DSA） |
| FXS SLIC | MaxLinear PEF32001VSV12（DUSLIC-xS / IBB12），经 EN7528 PCM1 + CSI SPI 连接，RJ11 接口 |
| USB | EN7528 xHCI + USB PHY；两个外部 USB 2.0 口（对应 `usb1-port1` / `usb1-port2`） |
| 电源 | 12 V / 1.5 A DC |

原厂 hcfg 中 SoC 侧的两条 USB 2.0 通道 `USB.hci.1/2` 均位于 xHCI 的 `usb1`（480 Mbps），`usb2` 是未接到外部接口的 USB 3.1 root hub。

## 接口

| 接口 | 描述 |
| --- | --- |
| 电源 | DC 12 V ×1 |
| 网口 | 4×GE RJ45；物理 LAN1–LAN3 为 LAN，LAN4 在 OpenWrt 默认配置中作为 WAN（DHCP） |
| 光纤 | 1×GPON（BOSA）；OpenWrt 默认不启用激光/TX |
| 电话 | 1×RJ11 FXS |
| USB | 2×USB 2.0 Type-A |
| Wi-Fi | 2.4 GHz 2×2 802.11n + 5 GHz 2×2 802.11ac |
| 按键 | Reset / WLAN / WPS / LED 总开关 |
| LED | 电源 / PON / 光信号 / Internet / VoIP / WPS / USB1 / USB2 / LAN1–LAN4 / 2.4G / 5G |

原厂无独立 VBUS 控制 GPIO；OpenWrt 用 always-on 的 5 V/3.3 V fixed regulator 描述 USB 供电。

## LED 与按键

LED/按键 GPIO 来自原厂 `/usr/hwconfig/G1425MB/hcfg.conf`、`led.conf` 及 `tcledctrl.ko` 逆向结果。

| LED class | 功能 | GPIO / 来源 | OpenWrt 行为 |
| --- | --- | --- | --- |
| `green:power` | 电源 | GPIO8，低有效 | 常亮 |
| `green:led-enable` | LED 总使能 | GPIO9，低有效 | 1=整组亮，0=全灭 |
| `green:pon` | PON | GPIO6，低有效 | 保留原有触发 |
| `green:optlink` | 光信号/LOS | GPIO7，低有效 | 保留原有触发 |
| `green:inet` | Internet | GPIO4，低有效 | 保留原有触发；UCI `dev` 可选改为 `wan1` |
| `green:voip` | VoIP | GPIO1，低有效 | 保留原有触发 |
| `green:wps` | WPS | GPIO29，低有效 | 保留原有触发 |
| `green:usb1` / `usb2` | USB1 / USB2 | GPIO28 / GPIO23，低有效 | 保留原有触发 |
| `green:lan1` / `lan2` / `lan3` | LAN1–3 | GPIO31 / 33 / 35，低有效 | 仅 link 亮，不随流量闪 |
| `green:lan4` | LAN4（WAN） | GPIO37，低有效 | 仅 `wan1` link 亮，不随流量闪 |
| `mt76-phy0` | 2.4G | MediaTek MT7603/mt76 | `trigger=none`、`brightness=0`，常亮 |
| `mt76-phy1` | 5G | MT7613 LED1 / MCU 命令 | `trigger=none`、`brightness=0`，常亮 |

| 按键 | GPIO | Linux key | OpenWrt 行为 |
| --- | ---: | --- | --- |
| Reset | GPIO0 | `KEY_RESTART` | base-files 默认逻辑 |
| WLAN | GPIO32 | `KEY_WLAN` | `wlan` 脚本：AP down/up |
| WPS | GPIO30 | `KEY_WPS_BUTTON` | base-files `/etc/rc.button/wps`，未做额外逻辑 |
| LED 开关 | GPIO34 | `KEY_LIGHTS_TOGGLE` | `g1425mb-leds toggle`：全灭/恢复，状态在 `/var/run`，重启后默认开 |

LED 相关的几个板级问题：

- **LAN LED**：EN7528 复位后把 GPIO31/33/35/37 复用为 switch LAN LED 功能，单独写 `gpio-leds` 不会改变物理灯。`pinctrl-en7528` 新增 GPIO request 回调，在申请 GPIO30–37 时清除 SCU `0x1fa2015c` 中对应的 `GPIO_LANx_LEDy_MODE` 位，把焊盘切回 GPIO。
- **5G LED**：不在 EN7528 GPIO 上，也不受 `mt76-phy1` 普通寄存器路径控制；它由 MT7613 固件的 LED1 MCU 命令驱动。`package/kernel/mt76` 中补丁 `999-mt7615-5g-led-mcu.patch` 在 steady on/off 时发送 `mt76_mcu_send_msg(&dev->mt76, 0x17ed, req, 8, false)`，负载为 `{ led_idx=1, enhance=0x02000002 / 0x01000000 }`。
- **LED 小插件**：`g1425mb-leds` 提供 `on|off|toggle|status|restore|wifi-wait`；`wifi-wait` 后台等待 `mt76-phy0/1` LED class 出现后再设为常亮，避免启动时序导致 WiFi LED 继续闪。

## 调试串口

- **位置**：板载 3-pad 排针 **J431**，靠近 SoC。
- **参数**：`115200 8N1`，3.3 V TTL，无流控。
- **内核 console**：`ttyS0`，`console=ttyS0,115200`。
- **连接顺序**：GND/TX/RX 需用万用表或板图确认；接线前先共地。

串口从 bootbase 到 Linux 全程输出；固件启动时会在 3 秒内提示 `Press enter in 3 secs to enter boot command mode`，按回车可进入 bootbase 命令行。

## 启动与镜像格式

- **Bootloader**：不是 U-Boot，而是 EcoNet **bootbase v1.1**（2022-11-23 build）+ 内嵌 LZMA bootram。正常 tclinux 启动路径只检查 HDR3 的 magic、长度和 CRC32，不做 RSA/HMAC 验签；无需刷写 bootloader。
- **镜像格式 HDR3**：0x100 字节头，偏移 `0x0c` 为 reflected CRC32（init `0xffffffff`，无 final XOR），覆盖 `total_len - 0x100` 字节；`kernel_len@0x50`、`rootfs_len@0x54`。
- **CRC 与可写 UBI 分离**：OpenWrt 使用 kernel-only HDR3（写入 `kernel_a`），UBI 从 `ubi_a` 开始放在 HDR3 CRC 覆盖范围之外；若把可写 UBI 放进同一个 HDR3 `total`，`rootfs_data` 改写后会导致下次启动 CRC 失败。
- **Boot flag**：`mtd8`（flag）和 `mtd9`（flagback）各 0x40000 字节，前 20 字节记录 `active / curimg / startok / count / reserved`（5×u32，无校验和）。单 A 最终值为 `active=0, curimg=0, startok=1, count=14`，`g1425mb-boot-ok` 每次启动确保 A 槽 `startok=1`。
- **内存范围**：512 MiB 由两块 bank 组成：`0x00002000..0x1affdfff`（约 432 MiB）+ `0x9c000000..0x9fffffff`（64 MiB）；上部 `0x1b000000..0x1fffffff` 不是普通 RAM。

### 原厂分区（17 个 MTD）

| 偏移 | 名称 | 大小 |
| ---: | --- | ---: |
| `0x0000000` | bootloader | 256 KiB |
| `0x0040000` | romfile | 256 KiB |
| `0x0080000` | kernel（A） | 2.25 MiB |
| `0x02c0000` | rootfs（A） | 26.125 MiB |
| `0x2300000` | kernel_slave（B） | 2.25 MiB |
| `0x2540000` | rootfs_slave（B） | 26.125 MiB |
| `0x4580000` | bosa | 256 KiB |
| `0x45c0000` | ri | 256 KiB |
| `0x4600000` | flag | 256 KiB |
| `0x4640000` | flagback | 256 KiB |
| `0x4680000` | config | 10 MiB |
| `0x5080000` | data | 128 MiB |
| `0xd080000` | oopsfs | 6 MiB |
| `0xd680000` | log | 10 MiB |
| `0x0080000..0x2300000` | nsb_master（复合视图） | 34.5 MiB |
| `0x2300000..0x4580000` | nsb_slave（复合视图） | 34.5 MiB |
| `0x0000000..0xeb00000` | all_flash（线性视图） | 235 MiB |

`0xeb00000..0xee20000` 为保留空隙；`0xee20000..0x10000000` 为 BBT/BMT/reserve（143 块，live BBT 在块 1905，BMT 在块 2047）。`bosa`、`ri`、`config`、`flag`/`flagback`、`wifi_cal`、BMT/BBT 为单机/关键数据，正常升级不擦除。

### OpenWrt 单 A 分区（当前布局）

| 偏移 | 名称 | 大小 | 说明 |
| ---: | --- | ---: | --- |
| `0x0000000` | bootloader | 256 KiB | 原厂保留 |
| `0x0040000` | romfile | 256 KiB | 原厂保留 |
| `0x0080000` | kernel_a | 4.125 MiB | kernel-only HDR3（4 MiB 上限 + 128 KiB guard） |
| `0x04a0000` | ubi_a | 58.75 MiB | `rootfs` squashfs + `rootfs_data` UBIFS |
| `0x03f60000` | wifi_cal | 128 KiB | 2.4G EEPROM @0x0，5G EEPROM @0x400 |
| `0x03f80000` | reserved1 | 6 MiB | 原厂保留/只读 |
| `0x04580000` | bosa | 256 KiB | 原厂光模块校准 |
| `0x045c0000` | ri | 256 KiB | 设备 MAC/序列号等身份信息 |
| `0x04600000` | flag | 256 KiB | boot flag |
| `0x04640000` | flagback | 256 KiB | boot flag 备份 |
| `0x04680000` | config | 10 MiB | 原厂配置备份/保留 |
| `0x05080000` | openwrt_data | 154.5 MiB | `/data` UBIFS，1236 PEB |
| `0x0eb00000..0x10000000` | BMT/BBT reserve | 21 MiB | 不写入 |

`ubi_a` 内默认 `rootfs 44 LEB`（5.33 MiB）+ `rootfs_data 397 LEB`（48.07 MiB），overlay 可用约 36–40 MiB；`/data` 挂载为 `/dev/ubi1_0`，可用约 128–133 MiB。首次从原厂 Web 迁移进入 OpenWrt 时，`openwrt_data` 为空，`/etc/init.d/openwrt_data` 会自动 `ubiformat`、`ubimkvol` 并挂载 `/data`（`ubiformat` 必须静默输出，否则进度日志写满 procd 管道会卡住首次启动）。

## OpenWrt / ImmortalWrt 支持

当前验证平台为 **ImmortalWrt 25.12（Linux 6.12.103）single-A**。源码位于本地 fork：

| 仓库 / 分支 | 内核 | 状态 |
| --- | --- | --- |
| [alkaid-ops/immortalwrt `g1425mb/immortalwrt-25.12`](https://github.com/alkaid-ops/immortalwrt/tree/g1425mb/immortalwrt-25.12) | 6.12 | 已构建并在本机验证（当前设备运行此线） |
| [alkaid-ops/openwrt `g1425mb/openwrt-main`](https://github.com/alkaid-ops/openwrt/tree/g1425mb/openwrt-main) | 6.18 | 源码已同步，未重新构建/刷机验证 |
| [alkaid-ops/openwrt `g1425mb/openwrt-25.12`](https://github.com/alkaid-ops/openwrt/tree/g1425mb/openwrt-25.12) | 6.12 | 源码已同步，未重新构建/刷机验证 |

目标为 `econet/en7528`，设备 profile `nokia_g1425-mb-single-a`；DTS 文件名 `en7528_nokia_g1425-mb-single-a.dts`，`compatible = "nokia,g1425-mb-persistent", "econet,en7528"`（沿用共享 board_name 以兼容 sysupgrade）。6.12/6.18 树的补丁列表和包内容基本同步。

### 驱动

| 组件 | 芯片 / 硬件 | 驱动 | 状态 |
| --- | --- | --- | --- |
| 以太网 | EN7528 GMAC + QDMA/PPE | `econet-eth` + `kmod-econet-eth` | 已启用，LAN 可用 |
| 交换机 | EN7528 内部 MT7530-class GbE | `mt7530-mmio`（DSA） | 已修复 SCU soft reset 后正常 probe |
| SPI NAND | Micron MT29F2G01 | `spi-nand` + `econet,bmt` + UBI/UBIFS | 正常，BMT 7%/143/250 |
| 2.4 GHz Wi-Fi | MT7592N（MT7603E） | `mt7603e` / mt76 | ✅ 开源驱动，需 per-unit EEPROM |
| 5 GHz Wi-Fi | MT7613BEN（MT7663） | `mt7615e` / mt76 | ✅ 开源驱动，需 per-unit EEPROM |
| Wi-Fi LED | MT7613 LED1 | mt76 custom MCU patch | ✅ `0x17ed` LED 命令 |
| USB | EN7528 xHCI | `xhci-mtk` + `phy-en7528-usb` | ✅ 两个外部 USB 2.0 口供电/root hub 正常 |
| FXS | PEF32001VSV12 | `en75xx-pcm` / `en75xx-slic-dxs` / `en75xx-dxs-fxs` | ✅ 线路/语音/FXS 正常 |
| VoIP 用户态 | — | Asterisk + `asterisk-chan-en75xx` | ✅ 本地回环分机可用，未配置外线 |
| GPON 光模块 | UX3320S0 | `i2c-en7528-sif` + `optical_frontend` + `ux3320` | ✅ P1 只读识别/诊断 |
| GPON PHY/MAC | EN7528 PON | `phy-en7528-xpon` + `gpon-rxmon` | ✅ P2 RX-only；P3 TX 默认关闭 |
| LED/按键 | GPIO | `gpio-leds`、`gpio-keys`、`gpio-button-hotplug`、`pinctrl-en7528` | ✅ |
| 看门狗 | Airoha EN7581/EN7528 WDT | `airoha_wdt` | ✅ procd timeout 15 s clamp |

### 关键板级修复

- **EN7528 交换机复位**：6.12 backport 的 SCU reset-controller 偏移误用 EN7581 的 `0x00/0x04`，实际 EN7523/EN7528 reset bank 在 `0x1fb00830/0x1fb00834`。补丁 `108-net-dsa-mt7530-add-en7528-switch.patch` 在 `mt7988_setup()` 中对 `ID_EN7528` 向 `MT7530_SYS_CTRL`（`0x1fb5f000`）写 `SYS_CTRL_SW_RST | REG_RST`（`0x3`）软复位后再初始化。否则 bootbase 之后若 FDB 忙状态残留，会 `mt7530-mmio ... reset timeout`。
- **LAN LED pinctrl**：清 `SCU 0x1fa2015c` 中对应 `GPIO_LANx_LEDy_MODE` 位，把 GPIO31/33/35/37 从 switch LED 功能切回 GPIO。
- **5G LED**：见上文 LED 章节，需自定义 mt76 MCU 补丁，普通 `mt76-phy1` 寄存器路径无法点亮。
- **Wi-Fi 校准**：原厂每机校准在 `config` UBI 的 `/configs/mtk7592/RT30xxEEPROM.bin`（512 B）和 `/configs/mtk7612/RT30xxEEPROM.bin`（1536 B）。安装器或 `g1425mb-wifi` preinit 把二者拼成 128 KiB 的 `wifi_cal` 分区（2.4G @offset 0，5G @offset 0x400），mt76 通过 `mediatek,mtd-eeprom` 读取。校准后 2.4G 实测 17 dBm（CN 20 dBm 限制内），5G 实测 23 dBm。
- **USB 供电**：原厂 hcfg 无 VBUS GPIO，DTS 用 always-on `usb-vbus` 5.0 V 和 `usb-vusb33` 3.3 V fixed regulator 消除 xHCI 的 supply 警告。
- **procd 看门狗**：EN7528 WDT 计数为 SCU bus clock 一半，硬件上限约 17.2 s；procd 默认 30 s 会被 clamp，改为 15 s。
- **hostapd jail 权限**：镜像内 `/usr/share/hostap/*.uc`、`/etc/hosts`、`/etc/ethers` 需为 0644，否则 hostapd jail 报 Permission denied。
- **默认登录/默认 WiFi**：按 OpenWrt 规范镜像 root 密码为空（`/etc/shadow` `root:::`），首次登录 LuCI 设置密码；默认 AP 为开放网络（`G1425MB-2G` / `G1425MB-5G`，`encryption 'none'`），部署时请自行加 WPA2/3。

### 外设状态

- ✅ 正常
- 🟡 部分可用 / 有限验证
- ⬜ 未实现 / 未启用

| 外设 | 状态 | 备注 |
| --- | --- | --- |
| CPU / 512 MiB RAM | ✅ | 两段内存 bank 正常，HighMem 已启用 |
| SPI NAND / UBIFS / BMT | ✅ | BMT 7%/143/250，`rootfs_data` 与 `/data` 均可写 |
| 4×GE 网口（DSA） | ✅ | LAN1–3 + LAN4/WAN，mt7530-mmio probe 正常，无 reset timeout |
| 2.4 GHz Wi-Fi | ✅ | MT7603E，per-unit 校准，默认开放 AP，2.4G LED 常亮 |
| 5 GHz Wi-Fi | ✅ | MT7663/mt7615e，per-unit 校准，默认开放 AP，5G LED 经 MCU 命令常亮 |
| LAN LED | ✅ | LAN1–3 link-only，LAN4/WAN link；未插线灭 |
| LED 总开关 / 按钮 | ✅ | `lights_toggle` 全灭/恢复；重启默认开 |
| WLAN 按钮 | ✅ | AP down/up/txpower 恢复已验证 |
| Reset / WPS 按钮 | 🟡 | Reset 走 base-files 默认；WPS 仅保留 base-files 脚本，未做专用逻辑 |
| USB 2.0 ×2 | ✅ | 控制器、两个端口、5 V/3.3 V 供电、usb-storage 正常；尚未插 U 盘做枚举测试 |
| FXS 电话口 | ✅ | PEF32001、DXS FW `0x2010300`、BBD IBB12、摘挂机/振铃/PCM 正常 |
| Asterisk（FXS VoIP） | ✅ | 本地 dialplan 600 Echo 回环测试通过；未配置外部 SIP trunk/注册 |
| LuCI / uhttpd / SSH | ✅ | HTTP/HTTPS 登录页正常；dropbear 监听 22；空密码首次 SSH 可用 |
| sysupgrade | ✅ | single-A `platform.sh` 布局检测/校验通过，`sysupgrade -T` 通过，keep-config 升级保留 `/data` |
| `/data` 独立分区 | ✅ | 154.5 MiB UBI，挂载 `/dev/ubi1_0`，冷启动数据保留 |
| GPON 光模块 P1 | ✅ | UX3320S0 @ I2C0 100 kHz，BOSA 0x800 双 CRC 校验通过 |
| GPON RX-only P2 | ✅ | EN7528 PON PHY/rxmon 绑定、laser off、`sync=0`（测试时无光纤/OLT） |
| GPON TX / OLT 注册 | 🟡 | P3 代码在镜像内但 `g1425mb-fibre.main.enabled=0`，未 arm、激光保持关闭 |
| OMCI | 🟡 | `g1425mb-omci` 包在镜像中，默认不启用/不创建 POTS UNI |

### 固件产物（2026-12-21，ImmortalWrt 25.12）

```text
kernel.bin      3,432,138 B  sha256 a9b31235b5871481430c2c390bdc9d22409fe32a1774dfa9760cfaef2d8c607f
sysupgrade.bin 13,721,917 B  sha256 3857a64ede13da4f4c71a6b9c8467fcb1c45fb9ff8a89ec07075be951d27df03
slot_a_install 15,859,712 B  sha256 712880ae4275ae45c97eadb88a36ca9bbbb6966068b8d2ccbfcc6aade71096ac
ubi.bin        11,534,336 B  sha256 0bf7ed8a6c165b950eb91a2b0ef6c972691681738ffcf63e4bc71a8729cdb341
```

## 刷机与恢复

### 原厂 Web 升级中转包（免拆机/TTL）

已实现并实测一条从原厂 A 固件 Web UI 直接升级到 OpenWrt 单 A 的路径：

- 生成 HDR3 中转包：包含原始 OpenWrt `slot_a_install.bin`、`upgrade_tool.tar.lzma`（`script.sh`、静态 MIPS 助手 `g1425mb-stock-flash`、`hdr.bin`、`flag-full.bin`、`meta.env`）和尾部 `image_info.txt`。
- 原厂 `libupgrade.so` 只校验 HDR3/子块 CRC，无加密签名；验证通过后以 root 执行 `script.sh`。
- 静态助手在擦除前先读取 `/configs` 下 2.4G/5G EEPROM 拼出 `wifi_cal`，恢复原始 OpenWrt HDR3 头，然后擦写 `mtd14`/`mtd15`、写入 `wifi_cal`、写 `flag`/`flagback`、擦除 `openwrt_data` 区域，最后直接 `reboot()`。因为原厂 rootfs 被擦除后动态库不可用，助手必须是静态链接并驻留在 tmpfs。
- 通过原厂 Web `/mobile_up.cgi` 上传：RSA 加密登录获取 `sid`/`lsid`，取 `csrf_token` 后按 multipart 顺序先发 `csrf_token` 再发文件字段。
- 实测结果：设备重启进入 OpenWrt，`mt7530-mmio` 无 reset timeout，`/data` 自动创建挂载，WiFi/LED/USB/FXS 均正常。
- 验证用中转包：15,885,563 B，sha256 `e2d33636ad5d8b3e75afccb894e236111538a9da8410fdb94aae2489150334f6`（工具在设备移植工作目录 `port-nokia-g1425-mb/tools/`）。

> 警告：单 A 中转包会覆盖原厂 A/B 两个槽并移除原厂回退；保留 bootloader、BMT/BBT、`bosa`、`ri`、`config`、`flag`/`flagback`、`wifi_cal`。刷前务必保留完整 NAND 备份和 UART 恢复能力。

### UART + RAM U-Boot 恢复

单 A 没有 B 槽或原厂回退，A 槽损坏时只能通过串口进入 bootbase，用 XMODEM 把 U-Boot 加载到 RAM，再经 TFTP 写入 `slot_a_install.bin`：

1. 串口连接 J431（115200 8N1），智能插座断电重启，在 3 秒提示时按回车进入 bootbase 命令模式。
2. 登录 bootbase 后执行 `xmdm 80020000 5cd12`，用 `sx` 把 U-Boot 二进制经 XMODEM 送入 RAM，然后 `jump 80020000`。
3. 在 U-Boot 设置 `ipaddr 192.168.31.200`、`serverip 192.168.31.132`、`netmask 255.255.255.0`；TFTP 服务器运行在 `192.168.31.132`。
4. `tftpboot 0x81000000 slot_a_install.bin` → `mtd erase spi-nand0 0x80000 0x3ee0000` → `mtd write spi-nand0 0x81000000 0x80000 0xf20000`。
5. 写 `flag`/`flagback`（`0x4600000` / `0x4640000`）为单 A `[0,0,1,14]`，`reset` 启动。
6. 首次启动 `openwrt_data` init 会自动格式化 `/dev/mtd11` 并创建 `/data`。

注意：U-Boot TFTP 对大于 16 MiB 的文件会损坏（实测偏移 0 被偏移 `0x1000000` 处的数据覆盖）；恢复原厂 mtd14/mtd15 时需用 <16 MiB 分块写入。当前 OpenWrt `slot_a_install.bin` 为 15.86 MiB，单文件安全。

## 问题与未实现

- **GPON TX / 激光**：P3 `g1425mb-gpon-onu` 代码已集成，但默认 `g1425mb-fibre.main.enabled=0`，未执行 dark test/arm；GPIO16（TX_DISABLE）和 GPIO21（TX_POWER_ENABLE）在 DTS 中 hog 为高。未做现网 OLT 注册、PLOAM/OMCI 实网验证；有光纤/OLT 后需按安全流程单独验证。
- **OMCI**：`g1425mb-omci` 默认关闭，不自动创建 POTS card/UNI；OMCI profile 和 OLT 互操作未验证。
- **外部 SIP**：Asterisk 仅提供本地 FXS 回环测试（600/601），未配置运营商 SIP trunk/registration；未做外部 SIP 呼叫。
- **USB 实插测试**：xHCI 控制器、两个外部口、供电、root hub 和 `usb-storage` 驱动已验证，但测试期间没有插 U 盘/外设；建议实际插拔确认枚举。
- **WPS 按钮**：仅保留 base-files 默认脚本，未实现专用 WPS 功能。
- **`green:inet` LED**：UCI `dev` 当前是逻辑接口 `wan`，如需稳定 link 触发可改为 `wan1`。
- **WAN 访问**：默认只配置 LAN1–3 + LAN4 WAN DHCP；LuCI/SSH 从 WAN 侧访问需要按现场网络加防火墙规则。
- **原厂数据备份**：`bosa`、`ri`、每机 Wi-Fi EEPROM、DXS 固件（`DXS_FW.bin` / `DXS_BBD_IBB12.bin`）属于单机/私有数据，不随公开源码分发；构建/刷机时必须从本机原厂备份取得。

## 参考

- [OpenWrt — target/linux/econet](https://github.com/openwrt/openwrt/tree/main/target/linux/econet)
- [OpenWrt forum — OpenWrt support for Zyxel PMG5617GA and EcoNet SoCs (first GPON support)](https://forum.openwrt.org/t/openwrt-support-for-zyxel-pmg5617ga-and-econet-socs-first-gpon-support/144231)
- [dtechterminal/g2425g-openwrt](https://github.com/dtechterminal/g2425g-openwrt) — 同 EN7528 的 G-2425G-A 社区移植，可复用 SoC/GPON/FXS 思路（镜像格式/flag/引脚不同，不能直接刷）
- [udaravima/Nokia-G_1425_G_B_GPON-NAND](https://github.com/udaravima/Nokia-G_1425_G_B_GPON-NAND) — 同系列 G-1425G-B 逆向资料（G-1425G-B 为 HDR2，G-1425-MB 为 HDR3）
- [zortald/gpon_openwrt](https://github.com/zortald/gpon_openwrt) / [gpon_openwrt_packages](https://github.com/zortald/gpon_openwrt_packages) — GPON 参考
- [pbs05/openwrt-pon-drivers](https://github.com/pbs05/openwrt-pon-drivers) / [openwrt-pon-userspace](https://github.com/pbs05/openwrt-pon-userspace) / [ponwrt](https://github.com/pbs05/ponwrt) — AN758x GPON/UBI 设计参考
- [Sirherobrine23/airoha_kernel](https://github.com/Sirherobrine23/airoha_kernel) / [airoha_voip](https://github.com/Sirherobrine23/airoha_voip) — Airoha 内核与 VoIP 参考
- [Linux wireless — MediaTek drivers](https://wireless.docs.kernel.org/en/latest/en/users/drivers/mediatek.html)
- [ChinaDSL — G-1425-MB 相关讨论](https://www.chinadsl.net/thread-178123-1-1.html)
- [Nokia G-1425G-B quick reference](https://www.nokia.com/asset/f/212608/)
