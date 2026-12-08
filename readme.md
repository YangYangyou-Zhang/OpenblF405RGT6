包含一个5v-dcdc（bec），一个大疆高清图传（可拓展4G数传）直插口，sbus接口，elrs接收机接口，gps接口，
icm42605/42688p（mpu6500）加速度计，SPL06（bmp280）气压计，12组PWM输出（支持dshut）。
目前已编译和兼容APM、INAV、BF、px4平台代码迁移工作进行中。
考虑到市面上大部分F405固件因为flash阉割功能，本飞控APM固件已支持空速管，光流计（包含测距仪），板载计算机外部激光雷达或视觉定位。
BF固件已加入SPL06气压计驱动，并支持BMP280按0x76/0x77两个地址自动识别；相关补丁见 firmware固件/src编译源代码资料/BF/patches/。
BF固件已启用microSD卡黑匣子（SPI2，FAT32格式，默认黑匣子设备为SD卡；无卡检测引脚，需上电前插卡）。
INAV固件同样已启用microSD卡黑匣子（SPI2，FAT32，默认黑匣子设备为SD卡）。
It includes a 5v-dcdc (bec), a DJI high-definition image transmission (expandable to 4G data transmission) direct plug-in port, SBUS interface, ELRS receiver interface, and GPS interface,
ICM42605/42688P (MPU6500) accelerometer, SPL06 (BMP280) barometer, 12 sets of PWM outputs (supporting DSHUT).
Currently, it has been compiled and is compatible with APM, INAV, BF, PX4 platform.
Considering that most F405 firmware on the market has been disabled of its flash function, our flight control APM firmware now supports airspeed tubes, optical flow meters (including rangefinders), and external lidar or visual positioning for on-board computers.
The Betaflight firmware now includes an SPL06 barometer driver and auto-detects BMP280 at both 0x76 and 0x77; see firmware固件/src编译源代码资料/BF/patches/.
Betaflight firmware now supports microSD blackbox logging (SPI2, FAT32; the default blackbox device is the SD card; insert the card before power-up as there is no card-detect pin).
INAV firmware also supports microSD blackbox logging (SPI2, FAT32; the default blackbox device is the SD card).

## 固件下载 / Firmware downloads

**PX4 当前固件包（主程序 + bootloader + 烧录说明）直接存放在仓库中**：[`firmware固件/built已编译固件/px4-f4bl/`](firmware固件/built已编译固件/px4-f4bl/)，包含 `openbl_f4bl_default.bin/.hex/.px4` 与 `bootloader/openbl_f405_bootloader.bin/.hex`，烧录步骤见 [`firmware固件/built已编译固件/README.md`](firmware固件/built已编译固件/README.md)。
The current PX4 package (**application + bootloader + flashing instructions**) ships in this repository: [`firmware固件/built已编译固件/px4-f4bl/`](firmware固件/built已编译固件/px4-f4bl/), with `openbl_f4bl_default.bin/.hex/.px4` and `bootloader/openbl_f405_bootloader.bin/.hex`; see [`firmware固件/built已编译固件/README.md`](firmware固件/built已编译固件/README.md) for flashing steps.

历史版本（APM/BF/INAV/旧 PX4）仍以 Release 附件形式发布：
Historical versions (APM/BF/INAV/older PX4) remain available as release assets:

- GitHub：<https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases>
- Gitee：<https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases>

| 标签 / Tag | 内容 / Contents |
|---|---|
| `apm-4.7.0` | ArduPilot 4.7.0，标准版与 bdshot 版两套（Copter / Plane / Sub / AntennaTracker、bootloader） |
| `betaflight-4.5.3` | Betaflight 4.5.3 目标 hex / target hex |
| `inav-9.0.1` | INAV 9.0.1 目标 hex / target hex |
| `px4-f4bl` | PX4 v1.17.0-alpha1 应用，使用与 ArduPilot 共用的引导程序（当前构建含 bootloader，见仓库 `built已编译固件/px4-f4bl/`）<br>PX4 v1.17.0-alpha1 application using the shared ArduPilot bootloader (the current build including the bootloader ships in `built已编译固件/px4-f4bl/`) |

各版本的烧录说明与校验清单见 [`firmware固件/built已编译固件/README.md`](firmware固件/built已编译固件/README.md)。
Per-version flash notes and checksums: [`firmware固件/built已编译固件/README.md`](firmware固件/built已编译固件/README.md).

请注意，此飞控的 PX4 固件受 960 KB 应用分区限制：已编入 EKF2、完整多旋翼控制栈、6 路串口（全部 RX DMA）、12 路 PWM、OSD、蜂鸣器，参数与日志存放在 microSD 卡；不含固定翼/垂直起降（FW/VTOL）机型与 DShot/BDShot 驱动。bootloader 与 APM 共用。
Please note that the PX4 firmware of this flight controller is limited by the 960 KB application partition: it includes EKF2, the full multicopter control stack, 6 serial ports (all with RX DMA), 12 PWM outputs, OSD and the Beeper, with parameters and logs stored on the microSD card; fixed-wing/VTOL airframes and DShot/BDShot are not included. The bootloader is shared with APM.

请注意，使用APM固件时，如果不使用sbus接收机想要释放uart2号串口用于接elrs接收机或者数传链路设备时，
需要修改参数表BRD_ALT_CONFIG 引脚功能复用值为1（默认为0）来禁用sbus和释放uart为通用模式。
由于没有黑匣子芯片（如果没有安装SD卡）需要设置LOG_BACKEND_TYPE = 0，禁用日志功能。
Please note that when using APM firmware, if you want to free up UART2 serial port for connecting an ELRS receiver or a telemetry link device without using an SBus receiver,
The parameter table BRD_ALT_CONFIG needs to be modified by setting the pin function multiplexing value to 1 (default is 0) to disable SBus and release UART to general-purpose mode.
Due to the absence of a black box chip (if no SD card is installed), it is necessary to set LOG_BACKEND_TYPE = 0 to disable the logging function

PCB_BOM:https://oshwhub.com/yangyangyou/stm32f405_bl_matekf405_te_copy
请注意:此电路板为matekf405_te的改进版本，固件并不兼容。
Please note: This circuit board is an improved version of matekf405_te, and the firmware is not compatible.

PCB_BOM:https://oshwhub.com/yangyangyou/project_qvbuwenu
新增小型化穿越机专用飞控板卡（OpenblF405MINI系列），包含完整OSD、SD卡黑匣子和各种接口（所有接口均按照BF官方接口标准设计），包含大疆高清图传直插x1、GPS直插接口x1、四合一电子调速器直插、
I2C直插（空速管、测距仪）、串口直插x2（推荐elrs+数传电台）
New miniaturized flight controller board for FPV racing drones (OpenblF405MINI series), featuring full OSD, SD card black box, and various interfaces (all designed to BF official interface standards), including DJI HD video transmission direct plug x1, GPS direct plug x1, 4-in-1 ESC direct plug, I2C direct plug (airspeed sensor, rangefinder), serial port direct plug x2 (recommended ELRS + telemetry radio).

OpenblF405MINI
![p3](p3.png)

OpenblF405RGT6
![p1](p1.png)
![p2](p2.png)

代号说明Code Identifier Guide:
RGT6:40mmx80mm
MINI：40mmx40mm
(None)：mpu6500+bmp280
M：mpu6500+spl06
P：icm42605+spl06

如何快速入门APM：https://www.bilibili.com/video/BV1DJ7N61E1v

请注意，本设计为GPL3.0开源协议，允许商用，但需要标明原作者（洋洋柚/B站洋洋柚Y），无人机不是儿童玩具，使用时请遵守相关法律法规。
Please note that this design is under the GPL3.0 open-source protocol, which allows commercial use, but requires attribution to the original author (yangyangyou/bilibili 洋洋柚Y), and drones are not children's toys. Please abide by relevant laws and regulations when using it. 


