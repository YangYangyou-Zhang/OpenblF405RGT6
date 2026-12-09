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

源码、板级定义、补丁与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。
Sources, board definitions, patches and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).
