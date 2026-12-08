# Firmware package / 固件包

Current PX4 firmware for OpenblF405RGT6, with the shared bootloader, ready-to-flash images and flashing instructions.
适用于 OpenblF405RGT6 的当前 PX4 固件，包含共用的 bootloader、可直接烧录的镜像和烧录说明。

## Contents / 文件清单

| File | Size (B) | Address | Purpose / 用途 |
|---|---:|---|---|
| `px4-f4bl/openbl_f4bl_default.bin` | 980,688 | `0x08010000` | PX4 application, raw binary (DFU / STM32CubeProgrammer) |
| `px4-f4bl/openbl_f4bl_default.hex` | 2,758,487 | `0x08010000` | Same application as Intel HEX |
| `px4-f4bl/openbl_f4bl_default.px4` | 934,529 | — | QGroundControl package (application only; bootloader required) |
| `px4-f4bl/bootloader/openbl_f405_bootloader.bin` | 32,772 | `0x08000000` | ArduPilot/PX4-compatible bootloader (board id 18880) |
| `px4-f4bl/bootloader/openbl_f405_bootloader.hex` | 92,232 | `0x08000000` | Same bootloader as Intel HEX |

SHA-256:

```
c3a570daa9d360bcdf07825ac17b6eb7280ddf183467f09ff49088ef418f50c0  px4-f4bl/openbl_f4bl_default.bin
052ab0ff9d48652478f92202682670245549c644c3882dbb8a279634050ceb91  px4-f4bl/openbl_f4bl_default.hex
ca927cc4d54d8b31066891ef2ee65c96f7cefb1230c4d798663ae3a1b6e77578  px4-f4bl/openbl_f4bl_default.px4
b58e2395c75cda69a7200fe7f56bb36d4c5505ff44269aebcdf2cbe0be1a86be  px4-f4bl/bootloader/openbl_f405_bootloader.bin
32988cccdb90698c2f94df43ebcbb04cf9f6e3851a804ce847197eb062114e40  px4-f4bl/bootloader/openbl_f405_bootloader.hex
```

## Flash layout / 闪存布局

| Region | Address | Size | Notes |
|---|---|---|---|
| Bootloader | `0x08000000` | 64 KB (image 32,772 B) | Shared with ArduPilot, board id 18880, magic `OPENBLF405` |
| APM parameter sector | `0x08004000` | 16 KB | Reserved by the bootloader; **not used by PX4** (parameters live on the SD card) |
| PX4 application | `0x08010000` | 960 KB = 983,040 B | Current build 980,688 B (99.76 %) |

## Flashing / 烧录

### Method A — STM32CubeProgrammer over DFU (full chip, recommended)
### 方式 A — STM32CubeProgrammer + DFU（整片烧录，推荐）

1. Enter DFU: unplug USB, hold **BOOT0**, plug USB. The device appears as `STM32 BOOTLOADER` (USB1).
   进入 DFU：拔掉 USB，按住 **BOOT0**，再插 USB。设备显示为 `STM32 BOOTLOADER`（USB1）。
2. Full erase, then write bootloader and application:
   先整片擦除，再依次写入 bootloader 和应用：

```bash
STM32_Programmer_CLI.exe -c port=USB1 -e all
STM32_Programmer_CLI.exe -c port=USB1 -w bootloader/openbl_f405_bootloader.bin 0x08000000 -v
STM32_Programmer_CLI.exe -c port=USB1 -w openbl_f4bl_default.bin          0x08010000 -v
```

3. Unplug and plug USB again (cold boot). The board enumerates as a virtual COM port (`PX4 OpenblF405RGT6`).
   拔插一次 USB 冷启动。板子会枚举为虚拟串口（`PX4 OpenblF405RGT6`）。

> Always power-cycle after flashing: the STM32 DFU path can leave the USB stack in a state where MAVLink transmits but does not receive.
> 烧录后务必断电重启：否则可能出现 MAVLink 只发不收的状态。

### Method B — QGroundControl (application only)
### 方式 B — QGroundControl（仅更新应用）

The bootloader must already be present. In QGC: *Vehicle Setup → Firmware → Custom firmware file* and select `openbl_f4bl_default.px4`, then reconnect.
需要板内已有 bootloader。在 QGC：*载具设置 → 固件 → 自定义固件文件*，选择 `openbl_f4bl_default.px4`，完成后重新连接。

## SD card and parameters / SD 卡与参数

This build stores parameters on a FAT32 microSD card (`/fs/microsd/params`). Without a card, parameters are not persistent and the logger is unavailable.
本固件把参数存放在 FAT32 microSD 卡上（`/fs/microsd/params`）。不插卡时参数不保存，日志也不可用。

Recommended initial parameters (QGC or MAVLink), matching the tested dual-link configuration:
推荐初始参数（QGC 或 MAVLink），对应已验证的双链路配置：

| Parameter | Value | Meaning |
|---|---|---|
| `SYS_AUTOSTART` | `4001` | Quad-X airframe |
| `MAV_0_CONFIG` | `0` | Disable the TELEM1 MAVLink instance (frees ~14 KB) |
| `MAV_1_CONFIG` | `102` | Second MAVLink instance on TELEM2 (`/dev/ttyS2`) |
| `MAV_1_MODE` | `7` | minimal stream set for the UART link |
| `USB_MAV_MODE` | `7` | minimal stream set for the USB link |
| `SYS_USB_AUTO` | `2` | USB MAVLink autostart |
| `RC_INPUT_PROTO` | `6` (optional) | Force CRSF on the RC UART; default `-1` auto-scans |

Notes / 注意：

- After a **full-chip flash**, the first boot performs a parameter-version migration and the airframe/board defaults may appear not applied. Reboot once — the second boot applies them.
  **整片烧录后的第一次启动**会走参数版本迁移，机型/板级默认值看起来没生效；重启一次即可。
- The F405 has 128 KB SRAM + 64 KB CCM (≈ 174 KB heap). This build reduces MAVLink thread stacks, serial buffers and the logger buffer, and runs both MAVLink links in minimal mode so that airframe + 2 links + logging fit. `RAM usage too high` preflight warnings indicate a configuration change that costs too much memory.
  F405 只有 128 KB SRAM + 64 KB CCM（约 174 KB 堆）。本构建缩小了 MAVLink 线程栈、串口缓冲和日志缓冲，并让两路 MAVLink 都跑 minimal 模式，才能同时容纳机型 + 双链路 + 日志。
- TELEM2 default baud is `SER_TEL2_BAUD=921600`; set it to match your telemetry radio (e.g. 57600).
  TELEM2 默认波特率 `SER_TEL2_BAUD=921600`，接数传电台时按电台实际波特率修改。

## Release history / 历史发行版

Older releases remain available as release assets:
历史版本仍以 Release 附件形式提供：

| Tag | Contents | What to flash |
|---|---|---|
| [`apm-4.7.0`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/apm-4.7.0) | ArduPilot 4.7.0, two builds (`OpenblF405RGT6.4.7.0`, `OpenblF405RGT6-bdshot.4.7.0`) with `.apj` / `.bin` / `_with_bl.hex` and `AP_Bootloader` | Mission Planner / QGC: `.apj`; whole chip: `_with_bl.hex`; DFU: `.bin` |
| [`betaflight-4.5.3`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/betaflight-4.5.3) | Betaflight 4.5.3 target hex | Betaflight Configurator, DFU mode |
| [`inav-9.0.1`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/inav-9.0.1) | INAV 9.0.1 target hex | INAV Configurator, DFU mode |
| [`px4-f4bl`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/px4-f4bl) | PX4 v1.17.0-alpha1 application (older build) | QGC with the shared bootloader |
| [`apm-4.7.0`](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/apm-4.7.0) | Gitee mirror / Gitee 镜像 | |

Each release also carries `SHA256SUMS`; verify a download with `sha256sum -c SHA256SUMS`.
每个 Release 另附 `SHA256SUMS`，可用 `sha256sum -c SHA256SUMS` 校验。

Sources, board definitions, patches and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).
源码、板级定义、补丁与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。
