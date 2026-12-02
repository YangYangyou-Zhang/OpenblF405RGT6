# Firmware downloads / 固件下载

Compiled firmware for the OpenblF405RGT6 board is **not stored in this git repository**.
Every build is published as a release asset, so a clone of this repository contains sources only.

本仓库不存放编译好的固件二进制，克隆本仓库只包含源码。每个版本都作为 Release 附件发布。

| Platform | Releases (GitHub) | Mirror (Gitee) |
|---|---|---|
| All releases | <https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases> | <https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases> |

## Available releases

| Tag | Contents | What to flash |
|---|---|---|
| [`apm-4.7.0`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/apm-4.7.0) | ArduPilot 4.7.0 in two builds: `OpenblF405RGT6.4.7.0` (standard) and `OpenblF405RGT6-bdshot.4.7.0` (DShot). Each has ready-made hex files plus `bin/` with `arducopter`, `arduplane`, `ardusub`, `antennatracker` as `.apj` / `.bin` / `_with_bl.hex`, and `AP_Bootloader` | Mission Planner / QGC: `.apj`; whole-chip flash: `_with_bl.hex`; DFU: `.bin` |
| [`betaflight-4.5.3`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/betaflight-4.5.3) | Betaflight 4.5.3 target hex | Betaflight Configurator, DFU mode |
| [`inav-9.0.1`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/inav-9.0.1) | INAV 9.0.1 target hex | INAV Configurator, DFU mode |
| [`px4-f4bl`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/px4-f4bl) | PX4 v1.17.0-alpha1 application `openbl_f4bl_default.px4` | QGroundControl with the shared ArduPilot bootloader |

## 可用版本

| 标签 | 内容 | 烧录方式 |
|---|---|---|
| [`apm-4.7.0`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/apm-4.7.0) | ArduPilot 4.7.0，两套构建：`OpenblF405RGT6.4.7.0`（标准）与 `OpenblF405RGT6-bdshot.4.7.0`（支持 DShot）。各含现成的 hex，以及 `bin/` 下 `arducopter`、`arduplane`、`ardusub`、`antennatracker` 的 `.apj` / `.bin` / `_with_bl.hex` 和 `AP_Bootloader` | Mission Planner / QGC：`.apj`；整片烧录：`_with_bl.hex`；DFU：`.bin` |
| [`betaflight-4.5.3`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/betaflight-4.5.3) | Betaflight 4.5.3 目标 hex | Betaflight Configurator，DFU 模式 |
| [`inav-9.0.1`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/inav-9.0.1) | INAV 9.0.1 目标 hex | INAV Configurator，DFU 模式 |
| [`px4-f4bl`](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/px4-f4bl) | PX4 v1.17.0-alpha1 应用 `openbl_f4bl_default.px4` | 安装与 ArduPilot 共用的引导后，用 QGroundControl 烧录 |

Each release also carries a `SHA256SUMS` asset; verify a download with `sha256sum -c SHA256SUMS`.
每个 Release 另附 `SHA256SUMS`，可用 `sha256sum -c SHA256SUMS` 校验。

Sources, board definitions, patches and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).
源码、板级定义、补丁与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。
