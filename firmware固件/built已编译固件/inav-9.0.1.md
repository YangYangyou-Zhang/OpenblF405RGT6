> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/inav-9.0.1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/inav-9.0.1)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# INAV 9.0.1 — OpenblF405RGT6 (STM32F405RGT6, 1 MB flash, APJ board ID 18880) — flash / 烧录说明

The `.hex` is a **whole-chip image** linked from `0x08000000` (no separate bootloader is required).
`.hex` 是从 `0x08000000` 链接的整片镜像，**不需要单独的 bootloader**。

## Firmware file / 固件文件

| File | Size (B) | Notes / 说明 |
|---|---:|---|
| `inav/inav_9.0.1_OpenblF405RGT6.hex` | 1,784,498 | IMU orientation baked in; barometer auto-detect fixed / IMU 方向固化、气压计自动识别修复 |

SHA-256:

```
403d2fa4444a7c91f8a51caa096b8e4794d8ccbde09188ed26c3a6e37247a1b9  inav/inav_9.0.1_OpenblF405RGT6.hex
```

Build notes (2026-12-09) / 构建说明（2026-12-09）：

- **IMU orientation / IMU 方向**: the target bakes the IMU orientation into the firmware — `IMU_MPU6500_ALIGN = CW90_DEG_FLIP` (MPU6500 boards) and `IMU_ICM42605_ALIGN = CW270_DEG_FLIP` (ICM42605 variants). After a full-chip flash no manual board alignment is needed; `align_board_roll/pitch/yaw` stay 0.
  目标固件把 IMU 方向固化在固件里——MPU6500 板使用 `CW90_DEG_FLIP`，ICM42605 变体使用 `CW270_DEG_FLIP`；整片擦除刷入后无需手动校正，`align_board_*` 保持 0。
- **Barometer / 气压计**: BMP280 and SPL06 are auto-detected at both I2C addresses **0x76 and 0x77**. The autodetect order tries BMP280/SPL06 before MS5611, so the onboard baro (BMP280 at 0x77 on the RGT6, SPL06 on M/P variants) is selected correctly.
  BMP280 与 SPL06 都会在 **0x76/0x77** 两个地址自动识别；自动探测顺序中 BMP280/SPL06 优先于 MS5611，因此板载气压计（RGT6 的 BMP280 在 0x77，M/P 变体为 SPL06）能被正确选中。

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

INAV's FAT driver (asyncfatfs) only mounts a **FAT16/FAT32 volume inside an MBR partition table**. A partitionless "super floppy" card (for example one formatted by NuttX `mkfatfs`, as used by PX4, or `mkfs.vfat -I`) is rejected — `sd_info` in the CLI reports `Filesystem: Fatal - no FAT MBR partitions`. This is standard INAV behaviour, not an issue with this firmware build.

INAV 的 FAT 驱动（asyncfatfs）只挂载 **MBR 分区表内** 的 FAT16/FAT32 卷。无分区表的“超级软盘”卡（例如 PX4 的 NuttX `mkfatfs` 或 `mkfs.vfat -I` 生成的格式）会被拒绝——CLI `sd_info` 显示 `Filesystem: Fatal - no FAT MBR partitions`。这是 INAV 的通用行为，不是本固件的问题。

Prepare the card one of these ways / 两种准备方法（任选其一）：

- **PC card reader**: create an MBR partition table and format it as FAT32. Windows: `diskpart` → `select disk N` → `clean` → `create partition primary` → `format fs=fat32 quick`; or use the SD Association's SD Card Formatter.
  **电脑读卡器**：建立 MBR 分区表并格式化为 FAT32。Windows：`diskpart` → `select disk N` → `clean` → `create partition primary` → `format fs=fat32 quick`；或用 SD Card Formatter。
- **No card reader**: put the card in the board, connect USB, open the INAV CLI and run `msc`. The board reboots as a USB mass-storage device (`msc` only needs the card to initialize at block level, so it works even when the filesystem cannot be mounted); format the exposed disk on the PC as FAT32, then power-cycle the board.
  **没有读卡器**：把卡插在飞控上，USB 连接电脑，在 INAV CLI 里执行 `msc`。飞控重启成 U 盘模式（`msc` 只要求 SD 卡底层初始化成功，文件系统挂不上也能用）；在电脑上把出现的磁盘格式化为 FAT32，然后给飞控断电重启。

Verify / 验证：CLI `sd_info` → `Filesystem: Ready`.

- The board has no card-detect pin: insert the card **before power-up**; INAV initializes the SD card only once at boot (`blackbox_device = SDCARD` by default).
  本板没有卡检测引脚：必须在**上电前**插卡；INAV 只在启动时初始化一次 SD 卡（`blackbox_device` 默认 SDCARD）。
- Logs are written to `logs/LOGxxxxx.TXT`; with the default `blackbox_arm_control = 0`, logging starts when armed.
  日志写在 `logs/LOGxxxxx.TXT`；`blackbox_arm_control` 默认为 0，解锁后才开始记录。
- A card prepared this way (MBR + FAT32) also mounts normally in PX4 and ArduPilot.
  这样格式化的卡（MBR + FAT32）在 PX4 和 ArduPilot 下也能正常挂载。
