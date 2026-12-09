> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/betaflight-4.5.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/betaflight-4.5.3)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# Betaflight 4.5.3 — OpenblF405RGT6 (STM32F405RGT6, 1 MB flash, APJ board ID 18880) — flash / 烧录说明

The `.hex` is a **whole-chip image** linked from `0x08000000` (no separate bootloader is required).
`.hex` 是从 `0x08000000` 链接的整片镜像，**不需要单独的 bootloader**。

## Firmware file / 固件文件

| File | Size (B) | Notes / 说明 |
|---|---:|---|
| `Betafight/betaflight_4.5.3_STM32F405_OpenblF405RGT6.hex` | 1,365,730 | IMU orientation baked in / IMU 方向固化 |

SHA-256:

```
a606e64c0cbf48e7dcde311d96a2598c769b864ae5fe83efdbd22db99c574576  Betafight/betaflight_4.5.3_STM32F405_OpenblF405RGT6.hex
```

Build notes (2026-12-09) / 构建说明（2026-12-09）：

- **IMU orientation / IMU 方向**: `config.h` sets `GYRO_1_ALIGN = CW90_DEG_FLIP` for the airframe installation (board upside down, arrow pointing to the left side of the airframe). Betaflight derives the accelerometer alignment from the gyro alignment; `align_board_roll/pitch/yaw` stay 0 after a full-chip flash.
  `config.h` 将 `GYRO_1_ALIGN = CW90_DEG_FLIP` 固化进目标（倒装、板子箭头指向机体左侧）；Betaflight 由陀螺仪对齐推导加速度计对齐，整片擦除刷入后 `align_board_*` 保持 0。
- **Barometer / 气压计**: the BMP280 and SPL06 drivers are compiled in; `baro_hardware = AUTO` by default. Each driver probes I2C **0x76 first, then 0x77** (SDO/ADDR tied low or high).
  固件编入了 BMP280 与 SPL06 驱动，`baro_hardware` 默认 `AUTO`；两个驱动都会先探 **0x76**、再探 **0x77**（SDO/ADDR 接低或接高）。

## Flash / 烧录

> 本固件是单一整片 hex，可直接用 INAV/Betaflight Configurator 的 Firmware Flasher 烧录（整片擦除），无需手动指定地址。
> This is a single whole-chip hex and can be flashed directly with the INAV/Betaflight Configurator firmware flasher (full chip erase) — no manual addresses.

- **Betaflight Configurator / INAV Configurator**: *Firmware Flasher* → load the `.hex` → DFU mode (hold BOOT0 while plugging USB) → flash with "full chip erase".
- **STM32CubeProgrammer** (DFU / ST-Link):
  ```bash
  STM32_Programmer_CLI.exe -c port=USB1 -e all
  STM32_Programmer_CLI.exe -w <firmware>.hex -v
  ```

## Notes / 注意

- Flashing overwrites any installed APM/PX4 bootloader. Reflash the corresponding bootloader before switching back.
- 烧录会覆盖已安装的 APM/PX4 引导；切回前先烧回对应引导。

## SD card (blackbox) / SD 卡（黑匣子）

Same requirement as INAV: the card must be **FAT32 inside an MBR partition table**; a partitionless "super floppy" is rejected by `sd_info`. Prepare it on a PC with `diskpart` (`clean` → `create partition primary` → `format fs=fat32 quick`) or SD Card Formatter; with no card reader, run `msc` in the BF CLI, format the exposed USB drive, then power-cycle. Insert the card **before power-up** (no card-detect pin). With the default blackbox settings, logging starts when armed.

与 INAV 相同：SD 卡必须是 **MBR 分区表内的 FAT32**，无分区表的“超级软盘”会被 `sd_info` 拒绝。可在电脑上用 `diskpart`（`clean` → `create partition primary` → `format fs=fat32 quick`）或 SD Card Formatter 处理；没有读卡器时在 BF CLI 执行 `msc`，把出现的 U 盘格成 FAT32 后断电重启。**上电前插卡**（无卡检测引脚）；默认黑匣子配置下解锁后才开始记录。
