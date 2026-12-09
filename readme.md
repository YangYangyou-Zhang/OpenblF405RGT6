包含一个5v-dcdc（bec），一个大疆高清图传（可拓展4G数传）直插口，sbus接口，elrs接收机接口，gps接口，
icm42605/42688p（mpu6500）加速度计，SPL06（bmp280）气压计，12组PWM输出（支持dshut）。
目前已编译和兼容APM、INAV、BF、px4平台代码迁移工作进行中。
考虑到市面上大部分F405固件因为flash阉割功能，本飞控APM固件已支持空速管，光流计（包含测距仪），板载计算机外部激光雷达或视觉定位。
BF固件已加入SPL06气压计驱动，并支持BMP280按0x76/0x77两个地址自动识别；相关补丁见 firmware固件/src编译源代码资料/BF/patches/。
BF/INAV 固件已把 IMU 安装方向写入 target（BF `GYRO_1_ALIGN = CW90_DEG_FLIP`，INAV `IMU_MPU6500_ALIGN = CW90_DEG_FLIP`），整片擦除刷入后无需再手动设置板载安装方向。
INAV 固件同样编入 BMP280/SPL06 驱动，支持 0x76/0x77 两个地址自动识别；自动探测顺序中板载 BMP280/SPL06 优先于 MS5611（本板 BMP280 的 SDO 接 3.3V，地址为 0x77）。
BF固件已启用microSD卡黑匣子（SPI2，FAT32格式，默认黑匣子设备为SD卡；无卡检测引脚，需上电前插卡）。
INAV固件同样已启用microSD卡黑匣子（SPI2，FAT32，默认黑匣子设备为SD卡）。
注意：INAV/Betaflight 的 FAT 驱动要求 SD 卡为 **MBR 分区表 + FAT32**，不支持无分区表的“超级软盘”格式（例如 PX4 的 mkfatfs 写出的格式）。请在电脑上建立 MBR 分区并格式化为 FAT32（Windows diskpart 或 SD Card Formatter）；没有读卡器时，可在 INAV/BF 的 CLI 里执行 `msc`，把卡暴露成 U 盘后在电脑上格式化。格式化后 CLI `sd_info` 应显示 `Filesystem: Ready`。这是 INAV/BF 的通用要求，不是本固件的问题。
It includes a 5v-dcdc (bec), a DJI high-definition image transmission (expandable to 4G data transmission) direct plug-in port, SBUS interface, ELRS receiver interface, and GPS interface,
ICM42605/42688P (MPU6500) accelerometer, SPL06 (BMP280) barometer, 12 sets of PWM outputs (supporting DSHUT).
Currently, it has been compiled and is compatible with APM, INAV, BF, PX4 platform.
Considering that most F405 firmware on the market has been disabled of its flash function, our flight control APM firmware now supports airspeed tubes, optical flow meters (including rangefinders), and external lidar or visual positioning for on-board computers.
The Betaflight firmware now includes an SPL06 barometer driver and auto-detects BMP280 at both 0x76 and 0x77; see firmware固件/src编译源代码资料/BF/patches/.
Betaflight and INAV bake the IMU orientation into the target (`GYRO_1_ALIGN` / `IMU_MPU6500_ALIGN = CW90_DEG_FLIP`); no manual board alignment is needed after a full-chip flash.
INAV also includes the BMP280 and SPL06 drivers and auto-detects both at 0x76/0x77; its autodetect order tries the onboard BMP280/SPL06 before MS5611 (the BMP280 on this board is at 0x77, SDO tied to 3.3 V).
Betaflight firmware now supports microSD blackbox logging (SPI2, FAT32; the default blackbox device is the SD card; insert the card before power-up as there is no card-detect pin).
INAV firmware also supports microSD blackbox logging (SPI2, FAT32; the default blackbox device is the SD card).
Note: INAV/Betaflight's FAT driver requires the card to be **FAT32 inside an MBR partition table**; a partitionless "super floppy" (e.g. what PX4's `mkfatfs` creates) is not accepted. Format the card on a PC with an MBR partition table (Windows diskpart or SD Card Formatter); with no card reader, run `msc` in the INAV/BF CLI to expose the card as a USB drive and format it on the PC. Afterwards `sd_info` in the CLI should report `Filesystem: Ready`. This is standard INAV/BF behaviour, not an issue with this firmware.

## 固件下载 / Firmware downloads

所有已编译固件（APM / BF / INAV / PX4）均以 GitHub 与 Gitee 的 Release 附件形式发布；仓库只保留源码、板级定义、补丁与文档，不保存固件二进制。
All compiled firmware (APM / BF / INAV / PX4) is distributed as GitHub and Gitee release assets; the repository keeps source, board definitions, patches and documentation only — no firmware binaries.

- GitHub：<https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases>
- Gitee：<https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases>

| 标签 / Tag | 内容 / Contents |
|---|---|
| `apm-4.7.0` | ArduPilot 4.7.0，标准版与 bdshot 版两套（Copter / Plane / Sub / AntennaTracker、bootloader） |
| `betaflight-4.5.3` | Betaflight 4.5.3 目标 hex（IMU 方向固化）/ target hex with the IMU orientation baked in |
| `inav-9.0.1` | INAV 9.0.1 目标 hex（IMU 方向固化、气压计识别修复）/ target hex with IMU orientation and barometer detection fixes |
| `px4-f4bl` | PX4 v1.17.0-alpha1 应用，使用与 ArduPilot 共用的引导程序（Release 包含应用与 bootloader）<br>PX4 v1.17.0-alpha1 application using the shared ArduPilot bootloader (the release includes the application and bootloader) |

各版本的说明（描述、烧录方法、注意事项）见 [`firmware固件/built已编译固件/`](firmware固件/built已编译固件/) 下的各版本 md（也随 Release 发布）。
Per-version notes (description, flash method, precautions) are in the per-version md files under [`firmware固件/built已编译固件/`](firmware固件/built已编译固件/) (also included in the releases).

单一 `.hex` 整片镜像可直接用 INAV/Betaflight Configurator 的 Firmware Flasher 烧录；需要指定地址的 `.bin` 用 STM32CubeProgrammer；PX4 的 bootloader 用 INAV/Betaflight Configurator（或 STM32CubeProgrammer）烧录，之后用 QGroundControl 写入 `.px4`。
A single whole-chip `.hex` can be flashed directly with the INAV/Betaflight Configurator; `.bin` files with explicit addresses need STM32CubeProgrammer; the PX4 bootloader is flashed with the INAV/Betaflight Configurator (or STM32CubeProgrammer), after which QGroundControl writes the `.px4`.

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


