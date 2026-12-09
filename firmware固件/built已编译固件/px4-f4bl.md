> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/px4-f4bl) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/px4-f4bl)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# Firmware package / 固件包

Current PX4 firmware for OpenblF405RGT6, with the shared bootloader, ready-to-flash images and flashing instructions.
适用于 OpenblF405RGT6 的当前 PX4 固件，包含共用的 bootloader、可直接烧录的镜像和烧录说明。

## Contents / 文件清单

| File | Size (B) | Address | Purpose / 用途 |
|---|---:|---|---|
| `px4-f4bl/openbl_f4bl_default.bin` | 982,728 | `0x08010000` | PX4 application, raw binary (DFU / STM32CubeProgrammer) |
| `px4-f4bl/openbl_f4bl_default.hex` | 2,764,231 | `0x08010000` | Same application as Intel HEX |
| `px4-f4bl/openbl_f4bl_default.px4` | 937,941 | — | QGroundControl package (application only; bootloader required) |
| `px4-f4bl/bootloader/openbl_f405_bootloader.bin` | 32,772 | `0x08000000` | ArduPilot/PX4-compatible bootloader (board id 18880) |
| `px4-f4bl/bootloader/openbl_f405_bootloader.hex` | 92,232 | `0x08000000` | Same bootloader as Intel HEX |

SHA-256:

```
3c02a05efdb4375d9029250a389641b936800ed9f820651b46bd214fec7ae623  px4-f4bl/openbl_f4bl_default.bin
278e2a58351889ddbdec84fd6cb39e6407821c92113e6909095d2c3dac74cef7  px4-f4bl/openbl_f4bl_default.hex
d914d0cc9291fb16f7b5bba1188b865c054137efc87b9de9d4717615733c4710  px4-f4bl/openbl_f4bl_default.px4
b58e2395c75cda69a7200fe7f56bb36d4c5505ff44269aebcdf2cbe0be1a86be  px4-f4bl/bootloader/openbl_f405_bootloader.bin
32988cccdb90698c2f94df43ebcbb04cf9f6e3851a804ce847197eb062114e40  px4-f4bl/bootloader/openbl_f405_bootloader.hex
```

Build notes (2026-12-09): this build embeds the PX4 component metadata (`/etc/extras/component_general.json.xz`, `/etc/extras/actuators.json.xz`), so QGC's **Actuators** page (motor geometry and output mapping) works on this custom board, which has no metadata on PX4's S3 server. To free the flash for it, the airframe whitelist is now `4001, 6001, 7001, 8001, 9001` (4014/5001/14001 removed).
构建说明（2026-12-09）：本固件把 PX4 组件元数据（`/etc/extras/component_general.json.xz`、`/etc/extras/actuators.json.xz`）打进了 ROMFS，因此 QGC 的 **执行器** 页（电机几何与输出映射）在这块自定义板上可用（PX4 的 S3 上没有本板的元数据）。为腾出 Flash，机型白名单改为 `4001, 6001, 7001, 8001, 9001`（去掉 4014/5001/14001）。

## Flash layout / 闪存布局

| Region | Address | Size | Notes |
|---|---|---|---|
| Bootloader | `0x08000000` | 64 KB (image 32,772 B) | Shared with ArduPilot, board id 18880, magic `OPENBLF405` |
| APM parameter sector | `0x08004000` | 16 KB | Reserved by the bootloader; **not used by PX4** (parameters live on the SD card) |
| PX4 application | `0x08010000` | 960 KB = 983,040 B | Current build 982,728 B (99.97 %) |

## Flashing / 烧录

> PX4 烧录流程：先用 INAV/Betaflight Configurator 烧录 `bootloader/openbl_f405_bootloader.hex`（或用 STM32CubeProgrammer 把 `bootloader/openbl_f405_bootloader.bin` 写到 `0x08000000`），然后用 QGroundControl 写入 `openbl_f4bl_default.px4` 应用。
> PX4 flashing flow: flash `bootloader/openbl_f405_bootloader.hex` with the INAV/Betaflight Configurator (or write `bootloader/openbl_f405_bootloader.bin` to `0x08000000` with STM32CubeProgrammer), then use QGroundControl to write the `openbl_f4bl_default.px4` application.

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

### Method B — Bootloader via INAV/Betaflight Configurator + application via QGroundControl
### 方式 B — INAV/Betaflight 地面站更新 bootloader + QGroundControl 更新应用

Flash the bootloader hex with the INAV or Betaflight Configurator (*Firmware Flasher*, full chip erase), then write the application with QGC: *Vehicle Setup → Firmware → Custom firmware file* and select `openbl_f4bl_default.px4`, then reconnect. (If the bootloader is already present, the QGC step can be used alone.)
先用 INAV 或 Betaflight Configurator 的 Firmware Flasher 烧录 bootloader hex（整片擦除），然后用 QGC 写入应用：*载具设置 → 固件 → 自定义固件文件*，选择 `openbl_f4bl_default.px4`，完成后重新连接。（如果板内已有 bootloader，可只用 QGC 更新应用。）

## SD card and parameters / SD 卡与参数

This build stores parameters on a FAT32 microSD card (`/fs/microsd/params`). Without a card, parameters are not persistent and the logger is unavailable.
本固件把参数存放在 FAT32 microSD 卡上（`/fs/microsd/params`）。不插卡时参数不保存，日志也不可用。

Recommended initial parameters (QGC or MAVLink), matching the tested dual-link configuration:
推荐初始参数（QGC 或 MAVLink），对应已验证的双链路配置：

| Parameter | Value | Meaning |
|---|---|---|
| `SYS_AUTOSTART` | `4001` | Quad-X airframe |
| `MAV_0_CONFIG` | `0` | Disable the TELEM1 MAVLink instance |
| `MAV_1_CONFIG` | `102` | Second MAVLink instance on TELEM2 (`/dev/ttyS2`) |
| `MAV_1_MODE` | `7` | minimal stream set for the UART link |
| `USB_MAV_MODE` | `7` | minimal stream set for the USB link |
| `SYS_USB_AUTO` | `2` | USB MAVLink autostart |
| `SDLOG_BACKEND` | `0` | Skip the logger for the dual-link setup (frees ~13 KB; no logs). Use `1` when logging with a single link |
| `RC_INPUT_PROTO` | `6` (optional) | Force CRSF on the RC UART; default `-1` auto-scans |

Notes / 注意：

- After a **full-chip flash**, the first boot performs a parameter-version migration and the airframe/board defaults may appear not applied. Reboot once — the second boot applies them.
  **整片烧录后的第一次启动**会走参数版本迁移，机型/板级默认值看起来没生效；重启一次即可。
- The F405 has 128 KB SRAM + 64 KB CCM (≈ 174 KB heap). Measured on the final build: **two minimal MAVLink links + logger = 99.3–99.7 % RAM**, only ~0.5–1.2 KB free, which trips the `COM_RAM_MAX` (default 95 %) preflight check and blocks arming. The logger alone costs ≈ 13 KB at startup. With `SDLOG_BACKEND=0` (logger not started) the same dual-link setup is **91.7 %** with ~14.5 KB free and the check passes — but there are no logs. A single MAVLink link + logger is expected around the 95 % line and must be verified.
  F405 只有 128 KB SRAM + 64 KB CCM（约 174 KB 堆）。最终固件实测：**双 MAVLink minimal + logger = 99.3–99.7%**，仅剩 ~0.5–1.2 KB，会触发 `COM_RAM_MAX`（默认 95%）预检并阻止解锁；logger 启动时订阅全部主题，约吃 **13 KB**。设 `SDLOG_BACKEND=0`（不启动 logger）后同样的双链路为 **91.7%**、约 14.5 KB 余量，预检通过——但没有日志。单链路 + logger 预计在 95% 边缘，需要实测。
- TELEM2 default baud is `SER_TEL2_BAUD=921600`; set it to match your telemetry radio (e.g. 57600).
  TELEM2 默认波特率 `SER_TEL2_BAUD=921600`，接数传电台时按电台实际波特率修改。

## Known issues / 已知问题

- **Dual MAVLink links + logger exceed the RAM check.** With both links (USB + UART, both `minimal`) and the logger running, the heap sits at 99.3–99.7 %; the CPU/RAM preflight check (`COM_RAM_MAX`, default 95 %) reports `Preflight Fail: RAM usage too high` and blocks arming. At that level the logger's 4 KB write buffer, sensor calibration, MAVFTP transfers and the MAVLink shell also fail to allocate.
  **双 MAVLink + logger 会超过 RAM 预检。** 两路（USB + UART，均 minimal）加 logger 时堆占用 99.3–99.7%，`COM_RAM_MAX`（默认 95%）会报 `Preflight Fail: RAM usage too high` 并阻止解锁；此时 logger 的 4 KB 写缓冲、传感器校准、MAVFTP、MAVLink shell 也会分配失败。

  **Recommended / 推荐**: keep both links and set `SDLOG_BACKEND=0` (the logger is not started at all). Measured: 91.7 % RAM, ~14.5 KB free, preflight passes, calibration/FTP/shell work — at the cost of no logs.
  保留双链路并设 `SDLOG_BACKEND=0`（完全不启动 logger）：实测 91.7%、约 14.5 KB 余量，预检通过，校准/FTP/shell 可用；代价是没有日志。

  **Alternative / 备选**: keep the logger and use only one MAVLink link (e.g. telemetry radio on TELEM2 with `SYS_USB_AUTO=0`). This is expected to be around the 95 % line — verify after boot. Setting `COM_RAM_MAX=100` bypasses the check but is **not recommended**: with ~1 KB free the logger buffer and calibration still fail.
  保留 logger、只用一路 MAVLink（例如 TELEM2 数传 + `SYS_USB_AUTO=0`），预计在 95% 边缘，需要实测；把 `COM_RAM_MAX` 设为 100 可以绕过检查但**不推荐**：只剩 ~1 KB 时 logger 缓冲和校准仍会失败。

  Note: `MAV_CMD_PREFLIGHT_REBOOT_SHUTDOWN` (246) does not work on this board; parameter changes that require a reboot need a power cycle.
  注意：本板不响应 `MAV_CMD_PREFLIGHT_REBOOT_SHUTDOWN`（246），需要重启的参数改动只能靠断电重启。

- After a full-chip flash the first boot performs a parameter-version migration; airframe/board defaults may look unapplied — reboot once.
  整片烧录后的第一次启动会走参数迁移，机型/板级默认值看起来没生效——重启一次即可。

- **`param set-default` is broken in this port.** The airframe and board defaults in the startup scripts do not take effect, and running `param set-default` at runtime can hard-fault/reset the flight controller. Set parameters as **user values** (QGC parameter editor / MAVLink `PARAM_SET`, or the SD `/params` file). The shipped SD parameters already include the quad-X geometry and `PWM_MAIN_FUNC1..4`.
  **本移植固件的 `param set-default` 有问题。** 启动脚本里的机型/板级默认值不会生效，运行中执行 `param set-default` 还可能导致硬故障/复位。请把参数作为**用户值**设置（QGC 参数编辑器 / MAVLink `PARAM_SET`，或 SD 卡 `/params` 文件）。随附的 SD 参数已包含四轴 X 几何和 `PWM_MAIN_FUNC1..4`。

## Release history / 历史发行版

Older releases remain available as release assets:
历史版本仍以 Release 附件形式提供：

| Tag | Contents | What to flash |
|---|---|---|
| [`apm-4.7.0`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/apm-4.7.0) | ArduPilot 4.7.0, two builds (`OpenblF405RGT6.4.7.0`, `OpenblF405RGT6-bdshot.4.7.0`) with `.apj` / `.bin` / `_with_bl.hex` and `AP_Bootloader` | Mission Planner / QGC: `.apj`; whole chip: `_with_bl.hex`; DFU: `.bin` |
| [`betaflight-4.5.3`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/betaflight-4.5.3) | Betaflight 4.5.3 target hex | Betaflight Configurator, DFU mode |
| [`inav-9.0.1`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/inav-9.0.1) | INAV 9.0.1 target hex | INAV Configurator, DFU mode |
| [`px4-f4bl`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/px4-f4bl) | PX4 v1.17.0-alpha1 application (current build, 2026-12-09, with actuator metadata) | QGC with the shared bootloader |
| [`apm-4.7.0`](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/apm-4.7.0) | Gitee mirror / Gitee 镜像 | |

Each release also carries `SHA256SUMS`; verify a download with `sha256sum -c SHA256SUMS`.
每个 Release 另附 `SHA256SUMS`，可用 `sha256sum -c SHA256SUMS` 校验。

Sources, board definitions, patches and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).
源码、板级定义、补丁与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。
