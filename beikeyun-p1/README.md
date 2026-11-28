# Meibeike Beikeyun P1

English · [简体中文](README.zh-CN.md)

[Beikeyun official website (closed)](https://web.archive.org/web/20210730230732/http://www.meibeike.com/index.php/Product/index/cat_id/2)

The Beikeyun P1 is a private-cloud NAS appliance from Meibeike. Beyond basic personal cloud storage, the vendor built in a "share your idle bandwidth for rewards" mining scheme. When the scheme collapsed — rewards went to zero and the company shut down operations — large numbers of Beikeyun units flooded the second-hand market at rock-bottom prices.

![BeikeYun P1](images/beikeyun-p1.jpg)



## Hardware

| Specification | Description |
| ------------- | ----------- |
| Power | 12V/2.5A |
| PCB Revision  | RK3328 A3 |
| SoC           | Rockchip [RK3328](https://www.rock-chips.com/a/en/products/RK33_Series/2017/0118/829.html) @1.5Ghz / Quad-core Cortex A53 / 28nm / Mali-450MP4 GPU / 4K@60fps H.265/H.264/VP9 hardware decode / 1x USB3.0 + 1x USB2.0 |
| DRAM          | 2 * 512 MiB DDR3L Nanya [NT5CC256M16EP-EK](https://www.memory-distributor.com/nt5cc256m16ep-ek.html) / 4Gb / FBGA96 |
| eMMC          | 8 GiB Samsung [KLM8G1GETF-B041](https://www.samsung.com/semiconductor/estorage/emmc/KLM8G1GETF-B041/) / eMMC 5.1 / HS400 / FBGA153 |
| USB Hub controller | Genesys Logic [GL3520](http://www.genesyslogic.com/en/product_view.php?show=26) / 4 Ports USB Hub |
| Ethernet PHY | Realtek [RTL8211F](https://www.realtek.com/en/products/communications-network-ics/item/rtl8211f-i-cg) / 10/100/1000M |
| Power Switch | AIC [AIC1519D](https://www.analog.com.tw/AICWebAdm/upload/product/AIC1519.pdf) / Dual USB High-Side |
| DC-DC | MPS / marking: ALTH 734 |
| DC-DC | Joulwatt [JW5223](https://www.joulwatt.com/index1.html?re=product4&id=9681) |
| Size          | 137 * 87.8 * 36.3mm |

| Interface     | Description |
| ------------- | ----------- |
| DC-in         | 12V DC barrel jack |
| USB 3.0       | 4 * Host |
| USB 2.0       | 4-pin through-hole pads on the back of the board, see [Maskrom Mode](#maskrom-mode) |
| HDMI          | 1 * 2.0a |
| Ethernet      | 1 * 10/100/1000M RJ45 |
| LED           | Red and white LEDs |



## Images

Teardown and component photos are in [images](./images):

- [outside](./images/outside): device exterior — top, bottom and rear I/O
- [inside](./images/inside): mainboard top/bottom, the indicator LED sub-board and the NOR flash pads
- [chips](./images/chips): chip close-ups



## Debug UART

**baudrate**: `1500000`

![Debug UART](./images/debug/debug-uart.jpg)



## Loader Mode

Power on while holding the button shown below to enter U-Boot loader mode.

<img src="./images/debug/loader-mode.jpg" alt="loader-mode" style="zoom:25%;" />

## Maskrom Mode

The four through-holes on the right are the USB 2.0 download port — there is no physical USB connector on board; the signals are routed to these holes, so solder a pin header or socket to them first. The two contact points on the left are the MaskRom shorting pads; short them before powering on to enter Maskrom mode.

<img src="./images/debug/maskrom.jpg" alt="Maskrom Mode" style="zoom:25%;" />



## NOR Flash Pads

An unpopulated SOIC-8 SPI NOR flash footprint is reserved on the mainboard.

<img src="./images/inside/nor-flash-pad.jpg" alt="NOR flash pads" style="zoom:25%;" />



## Device Tree

- Rockchip BSP 

  [hanwckf/linux-rk3328 - rk3328-beikeyun.dts](https://github.com/hanwckf/linux-rk3328/blob/master/arch/arm64/boot/dts/rockchip/rk3328-beikeyun.dts)

- Linux LTS

  [unifreq/linux-6.18.y - rk3328-beikeyun-1296mhz.dts](https://github.com/unifreq/linux-6.18.y/blob/main/arch/arm64/boot/dts/rockchip/rk3328-beikeyun-1296mhz.dts)

- Linux Mainline (no upstream)

  [yjun123/linux - rk3328-beikeyun-p1.dts](https://github.com/yjun123/linux/blob/add_beikeyun_p1_support/arch/arm64/boot/dts/rockchip/rk3328-beikeyun-p1.dts)



## Mainline Linux

No driver patches are required for this device — all hardware is already supported by mainline Linux; only a device tree is missing.



### Peripheral Status

Actual (tested) status of each peripheral on the mainline kernel:

- ✅ works
- ❌ broken
- 🟡 partially working
- ⬜ untested

| Peripheral | Status | Notes |
| ---------- | ------ | ----- |
| eMMC | ✅ | |
| USB Hub | 🟡 | some ports enumerate USB drives as High-Speed devices |
| USB 2.0 | ✅ | usable after soldering a header or socket to the through-hole pads |
| Gigabit Ethernet | ✅ | |
| Video - HDMI | ✅ | |
| Audio - HDMI | ✅ | |
| LED | ✅ | |



## Mainline U-Boot



## Bootable Image

[hanwckf/build-beikeyun - ArchLinuxARM-aarch64-beikeyun-2019-09-16.img.xz](https://github.com/hanwckf/build-beikeyun/releases/download/v2019-9-16-1/ArchLinuxARM-aarch64-beikeyun-2019-09-16.img.xz)

- kernel: 4.4.182



## Blogs and Forums

[轶哥 - 贝壳云P1刷OpenWrt教程](https://www.wyr.me/post/627)

[libgcc - 贝壳云P1 刷机指南](https://www.jianshu.com/p/21d3954231dc)

> 掀开屏蔽罩后可以看到主板全貌，主板正面有一个USB焊盘，一个微动开关和一个TTL接口，需要自行焊接排针引出，此外还留有一个SPI FLASH焊盘；背面有DDR3空焊盘。

[smzdm - imsatan - 矿难无情人有情，垃圾佬的贝壳云的低成本改造之路。](https://post.smzdm.com/p/41348/)

[right.com.cn - h010310534 - 贝壳云P1 刷机指南](https://www.right.com.cn/forum/thread-563762-1-1.html)

> 个别硬盘需要禁用uas (USB Attached SCSI)

[zdns.com - wdmomoxx - 给贝壳云NAS添加OLED屏幕](https://www.znds.com/tv-1183784-1.html)

[anywlan.com - 我都能pin死你 - 矿渣贝壳云刷小钢炮不改壳子散热方案](https://www.anywlan.com/thread-442710-1-1.html)

[CSDN - 罗翔说刑法 - android 卸载状态码 贝壳云刷Android官改固件——氧气UI·贝壳云](https://blog.csdn.net/weixin_26642481/article/details/112137237)

[快,快到碗里来 - 贝壳云小钢炮root分区扩容](https://inpot.github.io/2020/07/23/%E8%B4%9D%E5%A3%B3%E4%BA%91%E5%B0%8F%E9%92%A2%E7%82%AEroot%E5%88%86%E5%8C%BA%E6%89%A9%E5%AE%B9/)



## Github

[hanwckf/build-beikeyun - scripts for build beikeyun firmware](https://github.com/hanwckf/build-beikeyun)

[Izumiko/PKGBUILD-beikeyun - PKGBUILD of linux-image, U-Boot, linux-firmware for Beikeyun P1. Archlinux ARM Image](https://github.com/Izumiko/PKGBUILD-beikeyun)

[Izumiko/uboot-beikeyun - mainline U-Boot for beikeyun P1](https://github.com/Izumiko/uboot-beikeyun)

[unifreq/linux-5.14.y](https://github.com/unifreq/linux-5.14.y)

[unifreq/arm64-kernel-configs - my arm64 kernel configs for armbian/openwrt , platform: amlogic/allwinner/rockchip](https://github.com/unifreq/arm64-kernel-configs)
