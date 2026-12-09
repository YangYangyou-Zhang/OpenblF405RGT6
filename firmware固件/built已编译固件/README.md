# 已编译固件 / Compiled firmware

所有已编译固件（APM / Betaflight / INAV / PX4）通过 GitHub 与 Gitee 的 Release 发布，本目录保存各版本发布包的说明（描述、烧录方法、注意事项）。固件文件本身不存放在仓库。
All compiled firmware (APM / Betaflight / INAV / PX4) is published via GitHub and Gitee Releases; this directory keeps the per-version release descriptions (flash methods, notes). Firmware files are not stored in the repository.

## 版本说明 / Version notes

| 版本 / Version | 说明 / Description | Release |
|---|---|---|
| ArduPilot 4.7.0 | [apm-4.7.0.md](apm-4.7.0.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/apm-4.7.0) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/apm-4.7.0) |
| Betaflight 4.5.3 | [betaflight-4.5.3.md](betaflight-4.5.3.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/betaflight-4.5.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/betaflight-4.5.3) |
| INAV 9.0.1 | [inav-9.0.1.md](inav-9.0.1.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/inav-9.0.1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/inav-9.0.1) |
| PX4 v1.17.0-alpha1 | [px4-f4bl.md](px4-f4bl.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/px4-f4bl) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/px4-f4bl) |

每个 Release 包含 ZIP、固件文件和 `SHA256SUMS`；解压后可用 `sha256sum -c` 校验。各版本说明与 Release 内的说明保持同步。
Each release contains a ZIP, firmware files and `SHA256SUMS`; verify with `sha256sum -c` after extraction. The notes here match the descriptions inside the releases.

## 烧录方式 / Flashing method

- 单一 `.hex` 整片镜像（APM/BF/INAV 的固件 hex、APM 的 `_with_bl.hex`、PX4 的 bootloader hex）可以直接用 **INAV Configurator 或 Betaflight Configurator 的 Firmware Flasher** 选择该 hex、整片擦除烧录，不需要手动指定地址。
- 需要分别指定地址的 `.bin` 文件（例如 bootloader + 应用两个 bin）用 **STM32CubeProgrammer** 按地址写入。
- **PX4**：先用 INAV/Betaflight Configurator 烧录 bootloader hex（或用 STM32CubeProgrammer 把 bootloader bin 写到 `0x08000000`），然后用 **QGroundControl** 写入 `.px4` 应用。
- A single whole-chip `.hex` (the APM/BF/INAV firmware hex, APM's `_with_bl.hex`, the PX4 bootloader hex) can be flashed directly with the **INAV Configurator or Betaflight Configurator Firmware Flasher** (full chip erase) — no manual addresses.
- Separate `.bin` files that require explicit addresses (e.g. bootloader + application) must be written with **STM32CubeProgrammer**.
- **PX4**: flash the bootloader hex with the INAV/Betaflight Configurator (or write the bootloader bin with STM32CubeProgrammer), then use **QGroundControl** to write the `.px4` application.

源码、板级定义、补丁与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。
Sources, board definitions, patches and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).
