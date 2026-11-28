# 美贝壳 Meibeike 贝壳云 P1

[English](README.md) · 简体中文

[贝壳云官网（已关闭）](https://web.archive.org/web/20210730230732/http://www.meibeike.com/index.php/Product/index/cat_id/2)

贝壳云 P1 是美贝壳（Meibeike）推出的私有云盘（NAS）硬件。除了基本的私有云存储功能外，官方还为其内置了"共享闲置带宽赚取收益"的挖矿玩法。随着项目矿难（挖矿收益归零、官方停止运营），大量贝壳云设备以极低的价格流入二手市场。

![BeikeYun P1](images/beikeyun-p1.jpg)



## 硬件

| 规格 | 描述 |
| --- | --- |
| 供电 | 12V/2.5A |
| PCB 版本 | RK3328 A3 |
| SoC | 瑞芯微 Rockchip [RK3328](https://www.rock-chips.com/a/en/products/RK33_Series/2017/0118/829.html) @1.5GHz / 四核 Cortex-A53 / 28nm / Mali-450MP4 GPU / 4K@60fps H.265/H.264/VP9 硬件解码 / 1x USB3.0 + 1x USB2.0 |
| 内存 | 2 * 512 MiB DDR3L 南亚 Nanya [NT5CC256M16EP-EK](https://www.memory-distributor.com/nt5cc256m16ep-ek.html) / 4Gb / FBGA96 |
| eMMC | 8 GiB 三星 Samsung [KLM8G1GETF-B041](https://www.samsung.com/semiconductor/estorage/emmc/KLM8G1GETF-B041/) / eMMC 5.1 / HS400 / FBGA153 |
| USB Hub 控制器 | 创惟 Genesys Logic [GL3520](http://www.genesyslogic.com/en/product_view.php?show=26) / 4 口 USB Hub |
| 千兆 PHY | 瑞昱 Realtek [RTL8211F](https://www.realtek.com/en/products/communications-network-ics/item/rtl8211f-i-cg) / 10/100/1000M |
| 电源开关 | AIC [AIC1519D](https://www.analog.com.tw/AICWebAdm/upload/product/AIC1519.pdf) / 双路 USB 高侧开关 |
| DC-DC | 芯源 MPS / 丝印：ALTH 734 |
| DC-DC | 杰华特 Joulwatt [JW5223](https://www.joulwatt.com/index1.html?re=product4&id=9681) |
| 尺寸 | 137 * 87.8 * 36.3mm |

| 接口 | 描述 |
| --- | --- |
| 供电口 | 12V DC 电源输入座 |
| USB 3.0 | 4 * Host |
| USB 2.0 | 板子背面，4P 通孔焊盘，见 [Maskrom 模式](#maskrom-模式) |
| HDMI | 1 * 2.0a |
| 以太网 | 1 * 10/100/1000M RJ45 |
| LED | 红色LED 和 白色 LED |



## 图片

拆解与器件照片位于 [images](./images)：

- [outside](./images/outside)：设备外观——顶面、底面与尾部接口
- [inside](./images/inside)：主板正反面与指示灯小板
- [chips](./images/chips)：芯片



## 调试串口

**波特率**：`1500000`

![调试串口](./images/debug/debug-uart.jpg)



## Loader 模式 

按住下图所示的按钮上电进入 U-Boot 的 loader 模式。

<img src="./images/debug/loader-mode.jpg" alt="loader-mode" style="zoom:25%;" />

## Maskrom 模式

右侧 4P 通孔焊盘为 USB 2.0 下载口——板上没有实体 USB 座，信号引到了这组通孔上，焊上排针或座子后即可使用。左侧两个触点为 MaskRom 短接点；上电前将其短接即可进入 Maskrom 模式。

<img src="./images/debug/maskrom.jpg" alt="Maskrom 模式" style="zoom:25%;" />



## NOR Flash 焊盘

主板上预留了 SOIC-8 SPI NOR Flash 焊盘，出厂未贴。

<img src="./images/inside/nor-flash-pad.jpg" alt="NOR Flash 焊盘" style="zoom:25%;" />

## 设备树

- Rockchip BSP 

  [hanwckf/linux-rk3328 - rk3328-beikeyun.dts](https://github.com/hanwckf/linux-rk3328/blob/master/arch/arm64/boot/dts/rockchip/rk3328-beikeyun.dts)

- Linux LTS

  [unifreq/linux-6.18.y - rk3328-beikeyun-1296mhz.dts](https://github.com/unifreq/linux-6.18.y/blob/main/arch/arm64/boot/dts/rockchip/rk3328-beikeyun-1296mhz.dts)

- Linux 主线（未上游）

  [yjun123/linux - rk3328-beikeyun-p1.dts](https://github.com/yjun123/linux/blob/add_beikeyun_p1_support/arch/arm64/boot/dts/rockchip/rk3328-beikeyun-p1.dts)



## 主线 Linux

该设备不需要任何驱动补丁——所有硬件均已被主线 Linux 支持，缺少设备树。



### 外设状态

各外设在主线内核上的实际（测试）状态：

- ✅ 正常
- ❌ 异常
- 🟡 部分可用
- ⬜ 未测试

| 外设         | 状态 | 备注                                    |
| ------------ | ---- | --------------------------------------- |
| eMMC         | ✅    |                                         |
| USB Hub      | 🟡    | 部分端口插入 U 盘枚举为 High Speed 设备 |
| USB 2.0      | ✅    | 需要焊接座子或者排针后可使用            |
| 千兆以太网口 | ✅    |                                         |
| 视频 - HDMI  | ✅    |                                         |
| 音频 - HDMI  | ✅    |                                         |
| LED          | ✅    |                                         |



## 主线 U-Boot



## 可启动镜像

[hanwckf/build-beikeyun - ArchLinuxARM-aarch64-beikeyun-2019-09-16.img.xz](https://github.com/hanwckf/build-beikeyun/releases/download/v2019-9-16-1/ArchLinuxARM-aarch64-beikeyun-2019-09-16.img.xz)

- 内核版本：4.4.182



## 博客与论坛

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
