# 已编译固件 / Compiled firmware

所有已编译固件（APM / Betaflight / INAV / PX4）均通过 GitHub 与 Gitee 的 Release 附件发布，本仓库不保存固件二进制。
All compiled firmware (APM / Betaflight / INAV / PX4) is published as GitHub and Gitee release assets; this repository does not store firmware binaries.

## 下载 / Downloads

| Tag | 内容 / Contents | GitHub | Gitee |
|---|---|---|---|
| `apm-4.7.0` | ArduPilot 4.7.0（标准版 + bdshot；Copter/Plane/Sub/AntennaTracker、bootloader） | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/apm-4.7.0) | [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/apm-4.7.0) |
| `betaflight-4.5.3` | Betaflight 4.5.3（IMU 方向固化） | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/betaflight-4.5.3) | [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/betaflight-4.5.3) |
| `inav-9.0.1` | INAV 9.0.1（IMU 方向固化、气压计 0x76/0x77 与探测顺序修复） | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/inav-9.0.1) | [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/inav-9.0.1) |
| `px4-f4bl` | PX4 v1.17.0-alpha1 应用 + 共用 bootloader | [GitHub](https://github.com/YangYangyou-Zhang/OpenblF405RGT6/releases/tag/px4-f4bl) | [Gitee](https://gitee.com/zhangyangyangyou/OpenblF405RGT6/releases/tag/px4-f4bl) |

每个 Release 包含 ZIP、固件文件和 `SHA256SUMS`；解压后可用 `sha256sum -c` 校验。各平台的烧录说明在对应 Release 的 README 中。
Each release contains a ZIP, firmware files and `SHA256SUMS`; verify with `sha256sum -c` after extraction. Per-platform flashing instructions are in the release README.

源码、板级定义、补丁与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。
Sources, board definitions, patches and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).
