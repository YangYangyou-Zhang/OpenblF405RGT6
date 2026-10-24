# Betaflight 4.5.3 气压计支持补丁

本目录是 OpenblF405RGT6 使用的 Betaflight 4.5.3 本地修改，用于支持板上的 **BMP280** 和 **SPL06-001** 气压计。

## 修改内容

| 文件 | 说明 |
|---|---|
| `src/main/drivers/barometer/barometer_spl06.c/.h` | **新增** SPL06-001 驱动（从 INAV 移植到 Betaflight 的 bus/baro API）。Betaflight 4.5.3 及上游 master 均不带 SPL06 驱动。 |
| `src/main/drivers/barometer/barometer_bmp280.c` | 原版只探测 I2C 地址 `0x76`；本板的 BMP280 SDO 接 3V3，地址为 `0x77`。修改为 `0x76` 读不到芯片 ID 时自动再试 `0x77`。 |
| `src/main/sensors/barometer.h` | `baroSensor_e` 增加 `BARO_SPL06 = 12`。 |
| `src/main/sensors/barometer.c` | 增加 SPL06 的默认参数推导、探测分支（AUTO 时在 BMP280 之后尝试）和头文件引用。 |
| `src/main/cli/settings.c` | `baro_hardware` 取值表增加 `"SPL06"`。 |

两个驱动都同时支持 `0x76` / `0x77`，因此同一份固件可自动识别 BMP280 与 SPL06 两种板型（`.config` 中同时定义了 `USE_BARO_BMP280` 和 `USE_BARO_SPL06`）。

## 应用方法

把本目录下的文件按相同相对路径覆盖到 Betaflight 4.5.3 源码树：

```
patches/drivers/barometer/*  ->  src/main/drivers/barometer/
patches/sensors/*            ->  src/main/sensors/
patches/cli/settings.c       ->  src/main/cli/
```

`config.h` 保持原样（已包含 `USE_BARO_BMP280`、`USE_BARO_SPL06`），放到 `src/config/configs/OpenblF405RGT6/`。

## 编译

Betaflight 4.5.3 官方工具链为 GCC 10.3.1。若使用其他 10.x 工具链，可覆盖版本检查：

```
make OpenblF405RGT6 ARM_SDK_DIR=<gcc-arm-none-eabi 目录> GCC_REQUIRED_VERSION=10.2.1 -j32
```

产物：`obj/betaflight_4.5.3_STM32F405_OpenblF405RGT6.hex`，FLASH 占用约 480 KB。

## 验证

烧录后连接 Betaflight Configurator：

- `status` 中应显示 Barometer；
- 若 AUTO 未识别，可在 CLI 中手动指定：
  - BMP280：`set baro_hardware = BMP280`
  - SPL06：`set baro_hardware = SPL06`

## 注意

这些是 Betaflight 公共源码的修改，升级 Betaflight 时会被覆盖；升级后需要重新应用本目录补丁。
