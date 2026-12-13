# Rokid Mini 若琪 繁星 RP105

[English](Readme.md) · 简体中文

Rokid 推出的一款入门级桌面智能音箱，配备 4 麦克风阵列、环形 RGB LED 灯环以及环形触摸按键。

![RP105](./Images/Exterior/RP105.jpg)



## 官方文档

~~https://developer.rokid.com/docs/rokidos-linux-docs/reference/dev_board/amlogic/usermanual_a113.html#amlogica113~~

https://github.com/rokid/docs/blob/master/rokidos-linux-docs/reference/dev_board/amlogic/usermanual_a113.md

目前无法获取原理图。



## 硬件

| 规格 | 描述 |
| ----------------- | ------------------------------------------------------------ |
| 尺寸 | 92×92×37mm |
| CPU 板 PCB 版本 | RM-MPEG-214G VER1.0 2017-12-25 |
| MIC 板 PCB 版本 | RM-MIC-01G VER1.0 2017-12-23 |
| 型号 | RP105 |
| SoC | 晶晨 Amlogic [A113X](https://www.amlogic.cn/product/stencil.html#Products/232/index.html)/四核 ARM Cortex-A53@1.5GHz |
| 内存 | 2Gb DDR3 SDRAM 南亚 Nanya [NT5CB128M16IP-EK](https://file.elecfans.com/web2/M00/73/A5/pYYBAGNXxrWAehC-ADVm5Z_TwYs953.pdf)/933MHz/DDR3-1866 |
| NAND 闪存 | 4Gb NAND Flash 三星 Samsung [K9F4G08U0F-SCB0](https://flashinfo.top/FlashInfo?pn=K9F4G08U0F)/SLC/1 Die |
| 无线模块 | 802.11b/g/n BT4.0 正基 AMPAK [AP6212](https://fccid.io/PJ5-AX905/User-Manual/User-manual-3321089.pdf)/C11310661 1905/1T1R |
| 立体声 DAC | 顺芯 Everest-semi [ES7154](https://www.pawpaw.cn/media/documents/2021-12/ES7154_DS.pdf)/I2S 音频输入 |
| 音频功放 | 华润矽威 Powtech [PT5305N](https://www.sunnyqi.com/blog/post/687.html)/3W/Class D |
| 电容触摸 IC | 微芯 Microchip [CAP1114](https://ww1.microchip.com/downloads/en/DeviceDoc/00002444A.pdf)/14 通道 |
| LED 驱动 1 | 芯成 ISSI [IS31FL3236A](https://assets.sourcengine.com/datasheets/aa297992-b93d-4ac6-847c-3ccfa56f72ec.pdf)/QFN-44/36 通道 |
| LED 驱动 2 | 芯成 ISSI [IS31FL3193](https://item.szlcsc.com/datasheet/IS31FL3193-DLS2-TR/2745272.html)/DFN-10/3 通道 |
| LED | 12 通道环形 RGB LED 灯环，由 *IS31FL3236A* 驱动；中央 RGB LED，由 *IS31FL3193* 驱动 |
| 触摸按键 | 9 个电容触摸按键，连接至 *CAP1114* |
| 麦克风 | 4 麦克风阵列 |
| 扬声器 | 单个 27mm 全频扬声器，4 Ω 阻抗，由 *PT5305N* 驱动 |



| 接口 | 描述 |
| ------------- | ---------------------------------------------------------- |
| USB Type-C | * 1，USB 2.0，供电与 ADB 调试（厂商固件） |
| 3.5mm Line-out | * 1，连接至 *ES7154* |



## 图片

设备拆解细节见 [Images](./Images)。



## Amlogic A113X

https://linux-meson.com/hardware.html

>- AXG：源自 GX 系列、面向音频/IoT 的 SoC，增强了音频与 MIPI DSI 显示支持，并提供 2 条 PCIe 2.0 x1 通道
>  - A113D
>  - A113X：与 A113D 类似，但没有 PCIe 和 MIPI DSI 输出

A113X 数据手册见 [Amlogic A113X datasheet](https://dl.21ic.com/download/a113x-361997.html)。



## 调试串口

调试串口位于 CPU 板 Type-C 接口附近的测试点上。

电平：3.3V

![Debug UART](./Images/Debug/CPU_Board_Debug_UART.jpg)




## LED

![Leds placement](Images/Led/Leds-placement.jpg)

| 驱动 IC | LED | 驱动 IC 引脚 |
| ----------- | ---- | ------------------------------------------------------------ |
| IS31FL3236A | 1 | <span style="color: green;">OUT1</span>、<span style="color: blue;">OUT2</span>、<span style="color: red;">OUT3</span> |
| | 2 | <span style="color: green;">OUT4</span>、<span style="color: blue;">OUT5</span>、<span style="color: red;">OUT6</span> |
| | .... | |
| | 12 | <span style="color: green;">OUT34</span>、<span style="color: blue;">OUT35</span>、<span style="color: red;">OUT36</span> |
| IS31FL3193 | 13 | <span style="color: red;">OUT1</span>、<span style="color: green;">OUT2</span>、<span style="color: blue;">OUT3</span> |

IS31FL3236A 与 IS31FL3193 的 SDB 引脚由同一个 GPIO 控制——*GPIOAO_3*。



## 触摸按键

触摸按键与 CAP1114 引脚的连接关系

<img src="Images/Touch/touch-keys-connection.jpg" style="zoom: 25%;" />



## 厂商固件设备树

从原始厂商固件中提取的设备树：

[rokid-mini-rp105-vendor-dump.dts](Dumps/dts/rokid-mini-rp105-vendor-dump.dts)



## 主线 U-Boot

主线 U-Boot 目前支持 AXG 系列、S400 开发板和 jethome-jethub。

NAND 支持仍在开发中，在 [mainline-u-boot-support-matrix](https://linux-meson.com/u-boot.html#mainline-u-boot-support-matrix) 中仍标记为 NO。

见 https://github.com/yjun123/u-boot/tree/amlogic

![image-20260424001008198](Images/Debug/Mainline-U-Boot-Output.png)



## 主线 Linux

主线 Linux 目前支持 AXG 系列、S400 开发板和 jethome-jethub。

见 https://github.com/yjun123/linux/tree/add_rokid_rp105_support



使用 [pyamlboot](https://github.com/superna9999/pyamlboot) 通过 Amlogic USB Boot 启动内核。

![img](Images/Debug/Mainline-Linux-Output.png)



要让 Rokid Mini RP105 的 IS31FL3236A 正常工作，需要修改现有的 **leds-is31fl32xx** 驱动，见：

https://github.com/yjun123/linux/commits/feat_is31fl32xx_enhanced/

要让 Rokid Mini RP105 的 IS31FL3193 正常工作，需要修改现有的 **leds-is31fl319x** 驱动，见：

https://github.com/yjun123/linux/commits/fix_is31fl319x

要让 Rokid Mini RP105 的 CAP1114 正常工作，需要修改现有的 **cap11xx** 驱动，见：

https://github.com/yjun123/linux/commits/add_cap1114_support



## 博客与论坛

[什么值得买 - 小瞄鹿@ROKID Mini RP105 若琪梵星智能音箱使用体验](https://post.smzdm.com/p/aek8kkx4/)

[CSDN - Leekwen@若琪智能音响Rokid硬件拆解及系统架构分析](https://blog.csdn.net/leekwen/article/details/79765854)

[Bilibili - 老刘玩机@Rokid Mini 若琪梵星 移动定制智能音箱拆解](https://www.bilibili.com/video/av797327309/)

~~[HardYun - laoliu@#53 Rokid Mini 若琪梵星 移动定制智能音箱拆解](http://www.hardyun.com/376.html)~~

[CNX-Software - JetHome JetHub D1 is a Linux automation controller based on Amlogic A113X SoC](https://www.cnx-software.com/2022/02/01/jethome-jethub-d1-linux-automation-controller-based-on-amlogic-a113x-soc/)

[CNX-Software - Amlogic A111, A112 & A113 Processors are Designed for Audio Applications, Smart Speakers](https://www.cnx-software.com/2017/09/09/amlogic-a111-a112-a113-processors-are-designed-for-audio-applications-smart-speakers/)

[CNX-Software - Amlogic A113X1 6-Mic Far-Field Devkit is Designed for Amazon Alexa](https://www.cnx-software.com/2018/01/11/amlogic-a113x1-6-mic-far-field-devkit-is-designed-for-amazon-alexa/)

[Zhihu - Rokid携新品Mini亮相AWE，真的能实现IoT全智能家居吗？](https://zhuanlan.zhihu.com/p/34409660)
