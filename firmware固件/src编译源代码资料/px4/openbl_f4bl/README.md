# openbl_f4bl — PX4 固件编译说明

基于 PX4-Autopilot v1.17.0-alpha1，适配 OpenblF405RGT6（F405 飞控）的板级移植。
应用分区 960 KB，已编入多旋翼完整飞行栈（EKF2、姿态/位置/速率控制、Navigator、MAVLink、日志、OSD、蜂鸣器、12 路 PWM、6 路串口）。
当前构建：**982,728 B / 983,040 B（99.97%），剩余 312 B**（含 QGC 执行器页所需的 `actuators.json.xz` 组件元数据）。

## 硬件平台

- **MCU**: STM32F405RGT6（Cortex-M4F, 168 MHz, 1 MB Flash, 128 KB SRAM + 64 KB CCM）
- **IMU**: ICM42605 / ICM42688P（SPI1 CS=PA4，`ROTATION_YAW_270`）/ MPU6000、MPU6500（SPI1 CS=PA4，`ROTATION_ROLL_180_YAW_270`），启动时按 `mpu6500 → mpu6000 → icm42688p → icm42605` 顺序探测；Yaw270 已折算进驱动旋转（飞控安装方向），`SENS_BOARD_ROT` 保持默认 0
- **气压计**: BMP280 / SPL06（I2C1 PB8/PB7，地址 0x76 与 0x77 依次探测）
- **磁力计**: 无板载，I2C1 外部探测 HMC5883、QMC5883L、QMC5883P、LIS3MDL
- **OSD**: AT7456E（SPI1，CS=PB12）
- **microSD**: SPI2，CS=PC1（FAT32；参数、日志、任务都存放在卡上）
- **蜂鸣器**: PB9（TIM11_CH1）
- **LED**: PA14 蓝色（ACT）、PA13 绿色（B/E），低电平点亮
- **ADC**: PC4 电池电压（ch14）、PC5 电流（ch15）、PB0 RSSI（ch8）、PC0 空速（ch10）
- **USB**: OTG FS（CDC ACM 虚拟串口 "openblF405"，自动启动 MAVLink）

## Flash 布局

| 区域 | 起始地址 | 大小 | 说明 |
|------|----------|------|------|
| Bootloader | `0x08000000` | 64 KB | 与 ArduPilot 共用的引导程序（板号 18880，magic `OPENBLF405`） |
| 参数扇区 | `0x08004000` | 16 KB | 引导程序保留区；PX4 固件不使用（参数已移到 SD 卡） |
| 固件 | `0x08010000` | 960 KB = 983,040 B | 当前构建占用 980,688 B |

## 串口映射

NuttX 关闭了串口重排序（`CONFIG_STM32_SERIAL_DISABLE_REORDERING=y`），ttyS 编号按 USART1→USART6 注册顺序固定：

| 硬件 | 设备 | 默认用途 | 默认参数 | 说明 |
|------|------|----------|----------|------|
| USART1 PA9/PA10 | `/dev/ttyS0` | TELEM 1 | `MAV_0_CONFIG=101` | MAVLink 数传 |
| USART2 PA2/PA3 | `/dev/ttyS1` | RC 输入 | `RC_PORT_CONFIG=300` | SBUS / CRSF / DSM 等串口接收机 |
| USART3 PC10/PC11 | `/dev/ttyS2` | TELEM 2 | `MAV_x_CONFIG=102` | 由 MAVLink 实例参数选用 |
| UART4 PA0/PA1 | `/dev/ttyS3` | TELEM 3 | `MAV_x_CONFIG=103` | 由 MAVLink 实例参数选用 |
| UART5 PC12/PD2 | `/dev/ttyS4` | GPS 1 | `GPS_1_CONFIG=201` | 默认 GPS 口 |
| USART6 PC6/PC7 | `/dev/ttyS5` | TELEM 4 | `MAV_x_CONFIG=104` | 由 MAVLink 实例参数选用 |

- 六路串口全部启用，默认波特率 57600，收发缓冲 300 B，**六路 RX 均启用 DMA**。
- 固件提供 3 个 MAVLink 串口实例（`MAV_0/1/2_CONFIG`），加上 USB CDC ACM，可同时运行 USB + 最多 3 路串口遥测。
- TELEM 2/3/4 不是固定独立的端口参数：把某个 `MAV_x_CONFIG` 设为 102/103/104 即可把该 MAVLink 实例放到对应串口。
- USB 虚拟串口随固件自动启动，QGroundControl 插 USB 即可连接。
- 不使用 PPM：PA3 归 USART2 RX，原来的 TIM9_CH2 PPM 输入已移除。

- **本板有效的串口功能码只有 7 个**：`0`=关闭、`101`=TELEM1(ttyS0)、`102`=TELEM2(ttyS2)、`103`=TELEM3(ttyS3)、`104`=TELEM4(ttyS5)、`201`=GPS1(ttyS4)、`300`=RC(ttyS1)。QGC 的串口下拉框可能显示更多通用选项（如 TELEM5–8、WiFi/Ethernet 等），那是 QGC 面向所有 PX4 板卡的公共列表；本固件没有网络协议栈与对应硬件，选这些值不会生效，请只使用上述 7 个。


## PWM 输出

12 路 DShot/PWM 输出（本版本为 **PWM/OneShot 输出，不含 DShot/BDShot 驱动**）：

| PWM | 引脚 | 定时器 | 说明 |
|-----|------|--------|------|
| 1 | PC9 | TIM8_CH4 | 电机/舵机 |
| 2 | PC8 | TIM8_CH3 | |
| 3 | PB15 | TIM1_CH3N | 互补通道，需框架补丁 `patches/io_timer.c` |
| 4 | PA8 | TIM1_CH1 | |
| 5 | PB11 | TIM2_CH4 | |
| 6 | PB10 | TIM2_CH3 | |
| 7 | PB3 | TIM2_CH2 | |
| 8 | PA15 | TIM2_CH1 | |
| 9 | PB14 | TIM12_CH1 | 无 DMA |
| 10 | PA6 | TIM3_CH1 | |
| 11 | PB1 | TIM3_CH4 | 与 PWM12 交换顺序，保证同一 TIM3 的通道连续 |
| 12 | PB6 | TIM4_CH1 | |

- 蜂鸣器占用 TIM11，高分辨率定时器（HRT）使用 TIM5，均与 PWM 不冲突。
- 若后续需要 DShot：TIM2/TIM3/TIM1/TIM8 的 DMA 映射已在 `timer_config.cpp` 中保留，但 DShot 与 USART3/UART4/USART6 的 RX DMA 共用 DMA 流，需二选一。

## 已编入的飞行资源

- **估计器**: EKF2（与 FMUv2 相同的精简特性集：关闭 AUXVEL、AUX_GLOBAL_POSITION、BARO_COMPENSATION、DRAG_FUSION、EXTERNAL_VISION、GNSS_YAW、SIDESLIP）
- **控制**: 多旋翼姿态/位置/速率控制、Flight Mode Manager、Control Allocator、Land Detector
- **任务与安全**: Commander、Navigator、Battery Status、Dataman、RC Update、Manual Control、Load Monitor
- **链路**: MAVLink（USB + 3 路串口）、GPS 驱动
- **日志与调试**: Logger（SD 卡）、param/ver/reboot/hardfault_log/tune_control（top/listener/uorb/dmesg 为腾出 Flash 未编入）
- **传感器驱动**: ICM42605、ICM42688P、MPU6000、MPU6500、BMP280、SPL06、HMC5883、QMC5883L、QMC5883P、LIS3MDL、板载 ADC
- **外设**: AT7456E OSD、Tone Alarm（PB9）、PWM Out、RC Input、USB CDC ACM

### 内置机型（ROMFS 白名单）

`init/rc.board_airframes` 只打包以下多旋翼机型，以节省 Flash：

| `SYS_AUTOSTART` | 机型 |
|-----------------|------|
| 4001 | 四轴 X |
| 6001 | 六轴 X |
| 7001 | 六轴 + |
| 8001 | 八轴 X |
| 9001 | 八轴 + |

（为给执行器元数据腾 Flash，去掉了 4014_s500、5001_quad_+、14001_generic_mc_with_tilt；需要时可在 `init/rc.board_airframes` 加回，但 Flash 只剩 312 B。）

固定翼/垂直起降（FW/VTOL）机型与模块未编入：960 KB 应用分区无法同时容纳多旋翼 + EKF2 + FW/VTOL 完整栈。

## 参数存储（SD 卡）

- `CONFIG_BOARD_PARAM_FILE="/fs/microsd/params"`，启动脚本 `rc.filepaths` 同步设置 `PARAM_FILE`。
- 参数、日志、任务均位于 microSD（FAT32）。**无 SD 卡时参数只在本次上电有效，重启后恢复默认值**，Logger 也不可用。
- 首次烧录后建议插卡上电，在 QGC 中完成机架选择与校准后执行一次 `param save`。
- 原 16 KB 片内参数扇区不再使用，已从固件初始化代码中移除。

## 编译

### 1. 部署板级配置

```bash
cp -r openbl_f4bl /home/<username>/PX4-Autopilot/boards/openbl/f4bl
```

### 2. 应用框架补丁

PX4 框架 `io_timer.c` 需要打补丁，使 TIM1/TIM8 的互补通道（CHxN，PWM 3 使用 PB15/TIM1_CH3N）能正常输出。

```bash
cp patches/io_timer.c /home/<username>/PX4-Autopilot/platforms/nuttx/src/px4/stm/stm32_common/io_pins/io_timer.c
```

`cmake/kconfig.cmake` 也需要打补丁：在 `CONSTRAINED_FLASH` 构建下把 `actuators.json.xz` 嵌入 ROMFS，并把 component_general 里的执行器 URI 指向 `mftp://etc/extras/actuators.json.xz`。否则 QGC 会去 PX4 的 S3 找本板元数据（`openbl_f4bl_default` 不存在，且执行器项没有 fallback），“执行器”页不会显示。

```bash
cd /home/<username>/PX4-Autopilot
git apply /path/to/patches/kconfig.cmake.patch
```

### 3. 编译固件

```bash
cd /home/<username>/PX4-Autopilot
make openbl_f4bl_default -j$(nproc)
```

### 4. 生成 HEX

```bash
arm-none-eabi-objcopy -O ihex build/openbl_f4bl_default/openbl_f4bl_default.elf \
    openbl_f4bl_default.hex
```

## 产物

| 文件 | 大小 | 说明 |
|------|------|------|
| `openbl_f4bl_default.bin` | 982,728 B | 原始固件（写入 `0x08010000`） |
| `openbl_f4bl_default.px4` | 937,941 B | PX4 固件包（QGC 烧录） |
| `openbl_f4bl_default.hex` | — | Intel HEX（可选） |

`firmware.prototype` 中 `image_maxsize` 为 983,040，超出时链接器与打包步骤都会报错。

## 烧录

> 固件与引导程序不存放在本仓库；请从 `px4-f4bl` Release 下载 ZIP 并解压，在解压目录执行以下命令。
> The firmware and bootloader are not stored in this repository; download and extract the `px4-f4bl` release ZIP and run these commands from the extracted directory.

```bash
# 首次 / 整片擦除后：引导程序 + 固件
STM32_Programmer_CLI -c port=usb1 -w bootloader/openbl_f405_bootloader.bin 0x08000000
STM32_Programmer_CLI -c port=usb1 -w openbl_f4bl_default.bin 0x08010000

# 已有引导程序：QGC 直接烧录 .px4（USB）
```

刷写完成后断电重启，让 USB-JTAG/下载模式退出后再连接 QGC。

## 修改文件清单

### 板级配置 (`boards/openbl/f4bl/`)

| 文件 | 说明 |
|------|------|
| `default.px4board` | 模块/驱动/串口映射、SD 参数文件 |
| `firmware.prototype` | 固件元数据（board_id=18880，image_maxsize=983040） |
| `init/rc.board_defaults` | 默认参数（BAT1、ATT_EN、SYS_HAS_MAG、CBRK_SUPPLY_CHK） |
| `init/rc.board_sensors` | 传感器探测顺序（IMU 旋转含 Yaw270 安装补偿、BMP280/SPL06、四类外部磁力计） |
| `init/rc.board_extras` | OSD 启动脚本 |
| `init/rc.board_airframes` | ROMFS 机型白名单 |
| `src/board_config.h` | GPIO/ADC/PWM/LED/蜂鸣器/HRT 定义，12 路 PWM |
| `src/timer_config.cpp` | 12 路 PWM 定时器/引脚映射，6 个定时器 |
| `src/spi.cpp` | SPI1（ICM42605/ICM42688P/MPU6000/MPU6500/OSD）、SPI2（SD） |
| `src/i2c.cpp` | I2C1 总线与外部设备 |
| `src/init.c` | 板级初始化（SPI、SD、ADC；片内参数 Flash 已移除） |
| `src/led.c` | LED 控制（PA14/PA13，低电平有效） |
| `src/usb.c` | USB VBUS（始终报告在线） |
| `src/CMakeLists.txt` | 板级驱动编译定义 |
| `nuttx-config/include/board.h` | 时钟/引脚复用（8 MHz→168 MHz） |
| `nuttx-config/include/board_dma_map.h` | DMA 映射 |
| `nuttx-config/nsh/defconfig` | NuttX 内核配置（6 路串口、全部 RX DMA、USB、FAT、ROMFS） |
| `nuttx-config/scripts/script.ld` | 链接脚本（flash: 0x08010000，960 KB） |

### PX4 框架修改

| 文件 | 说明 |
|------|------|
| `platforms/nuttx/src/px4/stm/stm32_common/io_pins/io_timer.c` | 添加 TIM1/TIM8 互补通道使能（CCxNE/CCxNP），补丁见 `patches/io_timer.c` |
| `cmake/kconfig.cmake` | 在 `CONSTRAINED_FLASH` 下把 `actuators.json.xz` 加入 ROMFS 和依赖，使 component_general 的执行器 URI 变为 `mftp://etc/extras/actuators.json.xz`（QGC 执行器页），补丁见 `patches/kconfig.cmake.patch` |

### NuttX Kconfig 路径修复（编译环境相关）

| 文件 | 说明 |
|------|------|
| `platforms/nuttx/NuttX/apps/Kconfig` | 将 `/home/openbl/` 替换为 `/home/<username>/` |
| `platforms/nuttx/NuttX/apps/*/Kconfig` | 同上（20 个子目录） |

## 双 MAVLink 链路与内存预算（2026-12 实板验证）

F405 仅有 128 KB SRAM + 64 KB CCM（堆 arena 174,336 B）。2026-12-09 最终固件实测：

| 配置 | 空闲 RAM | 余量 | 95% 预检 | 日志 |
|---|---:|---:|---|---|
| 双链路 minimal + logger | 99.3–99.7% | 0.5–1.2 KB | ❌ Fail（阻止解锁） | ✅ |
| 双链路 minimal + `SDLOG_BACKEND=0` | **91.7%** | ~14.5 KB | ✅ 通过 | ❌ |
| 单链路 + logger（预计） | ~95% | 边缘 | 需实测 | ✅ |

- **logger 启动成本约 13 KB**：rcS 的 `rc.logging` 执行 `logger start` 时，logger 订阅全部 uORB 主题（`new LoggerSubscription[...]`）并分配任务栈，约 13 KB。对比：双链路无 logger 91.7%，有 logger 99.3%。
- 早前“双链路 minimal 低于 95%”是**测量时机错误**：`/fs/microsd/etc/extras.txt` 在 rcS 中位于 `rc.logging` 之前（extras 会阻塞 rcS），自检快照是在 logger 启动前采的；logger 启动后即到 99%。任务数可作判据：logger 未启动 20 个任务，运行 22 个（logger 占 2 个）。
- `COM_RAM_MAX` 默认 95%。双链路 + logger 会触发 `Preflight Fail: RAM usage too high`（阻止解锁）；free ~1 KB 时 logger 的 4 KB 写缓冲、传感器校准、MAVFTP、shell 都会失败。
- 推荐（双链路）：`SDLOG_BACKEND=0` → 91.7%，预检通过，校准/FTP/shell 可用，但没有日志。
- 推荐（要日志）：只留一路 MAVLink（如飞行用 TELEM2 数传：`SYS_USB_AUTO=0`），logger 保持启动；预计 ~95%，需实测。
- 不推荐 `COM_RAM_MAX=100` 绕过检查：能解锁，但只剩 ~1 KB，logger 缓冲和校准仍会失败。
- 本板 `MAV_CMD_PREFLIGHT_REBOOT_SHUTDOWN`（246）不响应；需要重启的参数改动只能断电重启。

关键配置：

| 参数 | 值 | 说明 |
|---|---|---|
| `MAV_0_CONFIG` | `0` | 关闭 TELEM1 的 MAVLink 实例 |
| `MAV_1_CONFIG` / `MAV_1_MODE` | `102` / `7` | TELEM2 第二路，minimal 流集 |
| `USB_MAV_MODE` | `7` | USB 链路也用 minimal |
| `SYS_USB_AUTO` | `2` | USB MAVLink 自动启动 |
| `SDLOG_BACKEND` | `0` | 双链路方案：不启动 logger（无日志）；要日志时用 `1` 并只留单链路 |

配套的内存裁剪（已包含在本构建中）：

- `mavlink_receiver.cpp`：接收线程栈余量 2840 → 1536 B
- `mavlink_main.cpp`：主任务栈 2896 → 2048 B
- `rcS`：`LOGGER_BUF` 8 → 4 KB（日志写缓冲，解锁时才分配）
- NuttX：6 路 UART TX 300→128 B、RX 300→256 B；CDCACM RX/TX 600/2000→400/1200 B
- 去掉 `BOARD_ENABLE_LOG_HISTORY`（4.1 KB）与 `CONFIG_FS_PROCFS_MAX_TASKS` 128→32（约 2.3 KB）
- `CONFIG_SYSTEMCMDS_HIST` 未编入

## 已知限制

- **`param set-default` 在本移植固件中不生效，且运行中执行可能复位。** 启动脚本里的机型/板级默认值不会应用（`CA_ROTOR_COUNT`、`PWM_MAIN_FUNC*`、`BAT1_V_DIV`、`NAV_ACC_RAD`、`RTL_RETURN_ALT` 等都会停在固件默认）；在 shell 里执行 `param set-default` 还会触发数据总线硬故障（SD 上留有 `param` 任务的 crash dump）。参数请一律用**用户值**设置：QGC 参数页 / MAVLink `PARAM_SET` / SD 卡 `/params`。随附的参数文件已包含四轴 X 几何、`PWM_MAIN_FUNC1..4=101..104` 和 MIN/MAX=1100/1900。
- **不含 DShot/BDShot**：本版本只输出 PWM/OneShot；DShot 的定时器 DMA 与 USART3/UART4/USART6 RX DMA 冲突，且 Flash 余量不足。需要 DShot 时应单独构建裁剪版。
- **不含 FW/VTOL**：固定翼、垂直起降机型及对应模块未编入。
- **无 MS5611**：板上气压计为 BMP280/SPL06；不支持外部 MS5611。
- **无光流/测距/空速驱动**：`SENSORS_VEHICLE_OPTICAL_FLOW`、`SENSORS_VEHICLE_AIRSPEED` 未启用，EKF2 对应辅助特性也关闭。
- **SPI Flash 日志芯片（PC13）未使用**：PX4 日志与参数均使用 microSD。
- **Flash 余量 2.4 KB**：继续增加模块前需要先裁剪（例如去掉 OSD/蜂鸣器/部分磁力计驱动或进一步精简机型白名单）。
- 本版本已完成编译与静态核验（模块符号、串口脚本、参数元数据、机型白名单），**实机飞行验证尚未进行**。
