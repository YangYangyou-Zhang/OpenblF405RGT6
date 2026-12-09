> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/apm-4.7.0) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/apm-4.7.0)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# ArduPilot 4.7.0 — OpenblF405RGT6 (STM32F405RGT6, 1 MB flash, APJ board ID 18880) — flash / 烧录说明

Flash layout: APM bootloader `0x08000000` (64 KB region), application `0x08010000`.
The 16 KB sector at `0x08004000` belongs to the bootloader (APM parameter storage).

## Files / 文件

Two builds: `OpenblF405RGT6.4.7.0` (standard) and `OpenblF405RGT6-bdshot.4.7.0` (DShot). Each contains:

| File | Contents |
|---|---|
| `bin/AP_Bootloader.bin` / `.apj` | ArduPilot bootloader (`0x08000000`) |
| `bin/arducopter.bin` / `.apj`, `arduplane`, `ardusub`, `antennatracker` | Applications (require the APM bootloader) |
| `bin/*_with_bl.hex` | Combined image: bootloader + application, write at `0x08000000` |
| `多旋翼固件4.7.0*.hex`, `固定翼（倾转旋翼）固件4.7.0*.hex`, `AAT天线固件4.7.0*.hex` | Pre-made combined hex by vehicle type |

## Flash / 烧录

> APM 的合并 hex（`bin/*_with_bl.hex`、`多旋翼固件4.7.0*.hex` 等）是单一整片镜像，可直接用 INAV/Betaflight Configurator 的 Firmware Flasher 烧录，无需指定地址；只有 `bin/AP_Bootloader.bin` 这类需要地址的 bin 才用 STM32CubeProgrammer。
> APM's combined hex files (`bin/*_with_bl.hex`, `多旋翼固件4.7.0*.hex`, etc.) are single whole-chip images and can be flashed directly with the INAV/Betaflight Configurator firmware flasher without specifying addresses; only `.bin` files that need an address (e.g. `bin/AP_Bootloader.bin`) require STM32CubeProgrammer.

1. **Application only** — Mission Planner / QGroundControl: *Install Firmware → Custom .apj*.
2. **Whole chip** — STM32CubeProgrammer via DFU (hold BOOT0 while plugging USB) or ST-Link:
   ```bash
   STM32_Programmer_CLI.exe -c port=USB1 -e all
   STM32_Programmer_CLI.exe -w bin/arducopter_with_bl.hex -v
   ```
3. **Bootloader only** — `STM32_Programmer_CLI.exe -w bin/AP_Bootloader.bin 0x08000000 -v`.

## Notes / 注意

- PX4 uses its own bootloader on this board; flashing PX4 replaces the APM bootloader. Reflash `AP_Bootloader.bin` before returning to ArduPilot.
- Betaflight/INAV images are linked from `0x08000000` and overwrite the bootloader.
