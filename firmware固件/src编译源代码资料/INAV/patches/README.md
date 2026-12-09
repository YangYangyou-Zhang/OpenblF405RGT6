# INAV 9.0.1 板级补丁（MAX7456 启动保护 + 气压计地址回退）

本目录包含 OpenblF405RGT6 在 INAV 9.0.1 上需要的两个公共驱动补丁。

## 1. MAX7456（OSD）启动保护补丁

OpenblF405RGT6 板上预留了 AT7456E（模拟 OSD）焊盘，但**出厂通常不焊接**。INAV 9.0.1 原版 MAX7456 驱动在芯片不存在时有两个没有超时的等待循环，会导致启动永久卡死：

- `max7456WaitUntilNoBusy()`：读不到芯片时一直循环，并高速翻转 LED0；
- 清屏时等待 `DMM_CLEAR_DISPLAY` 的循环同样没有超时。

现象：上电后初始化走到 OSD 阶段卡住，USB 能枚举出 COM 口，但 MSP 不响应（看起来像“变砖”）。

### 修改内容

| 文件 | 修改 |
|---|---|
| `src/main/drivers/max7456.c` | 1) 软件复位等待改为检查 `MAX7456_RESET` 位，超时仍未清零即判定芯片不存在；2) 探测失败时 `busDeviceDeInit()` 并置 `state.dev = NULL`；3) 新增 `max7456IsDevicePresent()`；4) `max7456WaitUntilNoBusy()` 加 500 ms 超时；5) 清屏等待加 100 ms 超时。 |
| `src/main/drivers/max7456.h` | 声明 `max7456IsDevicePresent()`。 |
| `src/main/io/displayport_max7456.c` | `max7456DisplayPortInit()` 在芯片不存在时返回 `NULL`，`osdInit(NULL)` 会安全跳过 OSD。 |

设计目标：**保留 OSD 功能**。焊接了 AT7456E 的板子（如 OpenblF405MINI）仍可正常初始化 OSD；未焊接的 RGT6 自动跳过，不影响启动和 MSP。

## 2. 气压计地址回退与探测顺序补丁

RGT6 系列板载气压计有两种：BMP280（RGT6 标准版）和 SPL06（M/P 变体）。芯片的 SDO/ADDR 引脚可能接地（地址 0x76）或接高（地址 0x77）。本板（RGT6）的 BMP280 SDO 接 3.3V，实际地址是 **0x77**。

两个问题需要处理：

1. **地址只探 0x76**：INAV 9.0.1 的 bus 设备注册只使用默认地址 0x76，驱动本身没有 0x77 回退；APM、Betaflight、PX4 都会尝试两个地址。
2. **探测顺序**：INAV 原版自动探测顺序是 BMP085 → MS5607 → MS5611 → BMP280 → … → SPL06。MS5611 默认也在 0x77，其 `deviceDetect()` 只检查 0xA0 是否返回 0xFF（CRC 校验在后续的 `deviceInit()`，对 BMP280 可能偶发通过），会把 0x77 上的 BMP280 误判成 MS5611，导致 BMP280/SPL06 永远轮不到。

### 修改内容

| 文件 | 修改 |
|---|---|
| `src/main/drivers/barometer/barometer_bmp280.c` | `deviceDetect()` 先在当前地址（默认 0x76）重试，失败后切换到 0x77 再试；成功则保留新地址，两个地址都失败则恢复原地址。仅对 I2C 生效。 |
| `src/main/drivers/barometer/barometer_spl06.c` | 同上（芯片 ID 寄存器不同）。 |
| `src/main/sensors/barometer.c` | 自动探测顺序改为 **BMP085 → BMP280 → SPL06 → MS5607 → MS5611 → BMP388 → …**，让板载 BMP280/SPL06 优先；指定 `baro_hardware` 时的单项探测逻辑不变。 |

不改变 `baro_hardware = AUTO` 的默认行为和具体型号选择逻辑。

## 应用方法

按相同相对路径覆盖到 INAV 9.0.1 源码树：

```
patches/drivers/max7456.c                      -> src/main/drivers/max7456.c
patches/drivers/max7456.h                      -> src/main/drivers/max7456.h
patches/io/displayport_max7456.c               -> src/main/io/displayport_max7456.c
patches/drivers/barometer/barometer_bmp280.c   -> src/main/drivers/barometer/barometer_bmp280.c
patches/drivers/barometer/barometer_spl06.c    -> src/main/drivers/barometer/barometer_spl06.c
patches/sensors/barometer.c                    -> src/main/sensors/barometer.c
```

## 验证

烧录后：

- INAV Configurator 9.0.1 能正常连接（MSP 响应）；
- 未焊接 OSD 的板子不会尝试绘制 OSD；已焊接 AT7456E 的板子 OSD 功能不受影响；
- 气压计在 0x76 和 0x77 两种接法下都能被自动检测，且板载 BMP280/SPL06 优先于 MS5611（`status` 或 `sensors` 可看到识别结果）。

## 注意

这些是 INAV 公共驱动的修改，升级 INAV 时会被覆盖；升级后需要重新应用本目录补丁。
