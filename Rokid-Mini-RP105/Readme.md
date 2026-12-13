# Rokid Mini 若琪 繁星 RP105

English · [简体中文](Readme.zh-CN.md)

An entry-level desktop smart speaker launched by Rokid, featuring a 4-microphone array, a circular RGB LED ring and ring-shaped touch keys.

![RP105](./Images/Exterior/RP105.jpg)



## Official Documents

~~https://developer.rokid.com/docs/rokidos-linux-docs/reference/dev_board/amlogic/usermanual_a113.html#amlogica113~~

https://github.com/rokid/docs/blob/master/rokidos-linux-docs/reference/dev_board/amlogic/usermanual_a113.md

The schematic diagram is currently unavailable.



## Hardware

| Specifications    | Description                                                  |
| ----------------- | ------------------------------------------------------------ |
| Size              | 92×92×37mm                                                   |
| CPU board PCB rev | RM-MPEG-214G VER1.0 2017-12-25                               |
| MIC board PCB rev | RM-MIC-01G VER1.0 2017-12-23                                 |
| Model             | RP105                                                        |
| SoC               | Amlogic [A113X](https://www.amlogic.cn/product/stencil.html#Products/232/index.html)/Quad-Core ARM Cortex-A53@1.5GHz |
| DRAM              | 2Gb DDR3 SDRAM Nanya [NT5CB128M16IP-EK](https://file.elecfans.com/web2/M00/73/A5/pYYBAGNXxrWAehC-ADVm5Z_TwYs953.pdf)/933MHz/DDR3-1866 |
| NAND Flash        | 4Gb NAND Flash Samsung [K9F4G08U0F-SCB0](https://flashinfo.top/FlashInfo?pn=K9F4G08U0F)/SLC/1 Die |
| Wireless Module   | 802.11b/g/n BT4.0 AMPAK [AP6212](https://fccid.io/PJ5-AX905/User-Manual/User-manual-3321089.pdf)/C11310661 1905/1T1R |
| Stereo DAC        | Everest-semi [ES7154](https://www.pawpaw.cn/media/documents/2021-12/ES7154_DS.pdf)/I2S audio input |
| Audio Power Amp   | Powtech [PT5305N](https://www.sunnyqi.com/blog/post/687.html)/3W/Class D |
| Capacitive touch IC | Microchip [CAP1114](https://ww1.microchip.com/downloads/en/DeviceDoc/00002444A.pdf)/14 channels |
| Ring LED Driver IC | ISSI [IS31FL3236A](https://assets.sourcengine.com/datasheets/aa297992-b93d-4ac6-847c-3ccfa56f72ec.pdf)/QFN-44/36 channels |
| Center LED Driver IC | ISSI [IS31FL3193](https://item.szlcsc.com/datasheet/IS31FL3193-DLS2-TR/2745272.html)/DFN-10/3 channels |
| LED               | 12-channel circular RGB LED ring driven by *IS31FL3236A*, central RGB LED driven by *IS31FL3193* |
| Touch keys        | 9 capacitive touch keys connected to *CAP1114*               |
| Microphone        | 4-microphone array                                           |
| Speaker           | Single 27 mm full-range speaker, 4 Ω impedance, driven by *PT5305N* |



| Interface     | Description                                                |
| ------------- | ---------------------------------------------------------- |
| USB Type-C    | * 1, USB 2.0, power supply and ADB debug (vendor firmware) |
| 3.5mm Line-out| * 1, connected to *ES7154*                                 |



## Images

Device teardown details, see [Images](./Images)



## Amlogic A113X

https://linux-meson.com/hardware.html

>- AXG : Audio/IOT dedicated SoC derived from GX family with enhanced audio and MIPI DSI display support and 2xPCIe 2.0 x1 lanes
>  - A113D
>  - A113X: similar to A113D, without PCIe and MIPI DSI Output

The A113X datasheet is available on this [Amlogic A113X datasheet](https://dl.21ic.com/download/a113x-361997.html).



## Debug UART

The debug serial port is located at the test point near the Type-C port on the CPU Board.

Level: 3.3V

![Debug UART](./Images/Debug/CPU_Board_Debug_UART.jpg)




## LEDs

![LED placement](Images/Led/Leds-placement.jpg)

| Driver IC   | LED  | Driver IC Pin                                                |
| ----------- | ---- | ------------------------------------------------------------ |
| IS31FL3236A | 1    | <span style="color: green;">OUT1</span>, <span style="color: blue;">OUT2</span>, <span style="color: red;">OUT3</span> |
|             | 2    | <span style="color: green;">OUT4</span>, <span style="color: blue;">OUT5</span>, <span style="color: red;">OUT6</span> |
|             | .... |                                                              |
|             | 12   | <span style="color: green;">OUT34</span>, <span style="color: blue;">OUT35</span>, <span style="color: red;">OUT36</span> |
| IS31FL3193  | 13   | <span style="color: red;">OUT1</span>, <span style="color: green;">OUT2</span>, <span style="color: blue;">OUT3</span> |

The SDB pins of IS31FL3236A and IS31FL3193 are controlled by the same GPIO - *GPIOAO_3*.



## Touch keys

Connection of touch keys to CAP1114 pins

<img src="Images/Touch/touch-keys-connection.jpg" style="zoom: 25%;" />



## Vendor firmware device tree

Device tree extracted from the original vendor firmware:

[rokid-mini-rp105-vendor-dump.dts](Dumps/dts/rokid-mini-rp105-vendor-dump.dts)



## Mainline U-Boot

The mainline U-Boot currently supports the AXG series, the S400 development board, and the jethome-jethub.

NAND support is ongoing and remains marked as NO in the [mainline-u-boot-support-matrix](https://linux-meson.com/u-boot.html#mainline-u-boot-support-matrix).

see https://github.com/yjun123/u-boot/tree/amlogic

![image-20260424001008198](Images/Debug/Mainline-U-Boot-Output.png)



## Mainline Linux

The mainline Linux currently supports the AXG series, the S400 development board, and the jethome-jethub.

see https://github.com/yjun123/linux/tree/add_rokid_rp105_support_v7.3.y



Boot the kernel via Amlogic USB Boot using [pyamlboot](https://github.com/superna9999/pyamlboot).

![img](Images/Debug/Mainline-Linux-Output.png)



### Device Tree

- Rokid Mini RP105 (not upstream): [meson-axg-rokid-mini-rp105.dts](https://github.com/yjun123/linux/blob/add_rokid_rp105_support_v7.3.y/arch/arm64/boot/dts/amlogic/meson-axg-rokid-mini-rp105.dts)



### Drivers

Mainline support status of key peripherals.

| Component           | Chip                | Mainline driver                 | Status                                                       |
| ------------------- | ------------------- | ------------------------------- | ------------------------------------------------------------ |
| NAND Flash          | K9F4G08U0F-SCB0     | `meson-nand` (MTD RAW NAND)     | Mainline                                                     |
| WiFi                | AP6212 (BCM43430a1) | `brcmfmac`                      | Mainline                                                     |
| Bluetooth           | AP6212 (BCM43430a1) | `hci_uart` + `btbcm`            | Mainline                                                     |
| Ring LED driver IC  | IS31FL3236A         | `is31fl32xx`                    | Mainline. Driver support present; dt-bindings support and enhancements pending upstream submission [feat_is31fl32xx_enhanced](https://github.com/yjun123/linux/commits/feat_is31fl32xx_enhanced/) |
| Center LED driver IC | IS31FL3193         | `is31fl319x`                    | Mainline                                                     |
| Microphone          | -                   | `axg-pdm`                       | Mainline. Driver support present; dt-bindings not updated    |
| Speaker             | ES7154 + PT5305N    | `axg-sound-card` + `axg-tdmout` | Mainline                                                     |
| Capacitive touch IC | CAP1114             | `cap11xx` (input/keyboard)      | Mainline. CAP1114 support landed in 7.3                      |



### Peripheral status

Actual (tested) status of each peripheral on the mainline kernel:

- ✅ works
- ❌ broken
- 🟡 partially working
- ⬜ untested

| Peripheral           | Status | Notes |
| -------------------- | ------ | ----- |
| NAND Flash           | ✅     |       |
| WiFi                 | ✅     |       |
| Bluetooth            | ✅     |       |
| Ring LED driver IC   | ✅     |       |
| Center LED driver IC | ✅     |       |
| Microphone           | ❌     |       |
| Speaker              | ⬜     |       |
| Capacitive touch IC  | ✅     |       |



## Blogs and Forums

[什么值得买 - 小瞄鹿@ROKID Mini RP105 若琪梵星智能音箱使用体验](https://post.smzdm.com/p/aek8kkx4/)

[CSDN - Leekwen@若琪智能音响Rokid硬件拆解及系统架构分析](https://blog.csdn.net/leekwen/article/details/79765854)

[Bilibili - 老刘玩机@Rokid Mini 若琪梵星 移动定制智能音箱拆解](https://www.bilibili.com/video/av797327309/)

~~[HardYun - laoliu@#53 Rokid Mini 若琪梵星 移动定制智能音箱拆解](http://www.hardyun.com/376.html)~~

[CNX-Software - JetHome JetHub D1 is a Linux automation controller based on Amlogic A113X SoC](https://www.cnx-software.com/2022/02/01/jethome-jethub-d1-linux-automation-controller-based-on-amlogic-a113x-soc/)

[CNX-Software - Amlogic A111, A112 & A113 Processors are Designed for Audio Applications, Smart Speakers](https://www.cnx-software.com/2017/09/09/amlogic-a111-a112-a113-processors-are-designed-for-audio-applications-smart-speakers/)

[CNX-Software - Amlogic A113X1 6-Mic Far-Field Devkit is Designed for Amazon Alexa](https://www.cnx-software.com/2018/01/11/amlogic-a113x1-6-mic-far-field-devkit-is-designed-for-amazon-alexa/)

[Zhihu - Rokid携新品Mini亮相AWE，真的能实现IoT全智能家居吗？](https://zhuanlan.zhihu.com/p/34409660)
