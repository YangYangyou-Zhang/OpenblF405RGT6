# INAV 9.0.1 MAX7456（OSD）启动保护补丁

OpenblF405RGT6 板上预留了 AT7456E（模拟 OSD）焊盘，但**出厂通常不焊接**。INAV 9.0.1 原版 MAX7456 驱动在芯片不存在时有两个没有超时的等待循环，会导致启动永久卡死：

- `max7456WaitUntilNoBusy()`：读不到芯片时一直循环，并高速翻转 LED0；
- 清屏时等待 `DMM_CLEAR_DISPLAY` 的循环同样没有超时。

现象：上电后初始化走到 OSD 阶段卡住，USB 能枚举出 COM 口，但 MSP 不响应（看起来像“变砖”）。

## 修改内容

| 文件 | 修改 |
|---|---|
| `src/main/drivers/max7456.c` | 1) 软件复位等待改为检查 `MAX7456_RESET` 位，超时仍未清零即判定芯片不存在；2) 探测失败时 `busDeviceDeInit()` 并置 `state.dev = NULL`；3) 新增 `max7456IsDevicePresent()`；4) `max7456WaitUntilNoBusy()` 加 500 ms 超时；5) 清屏等待加 100 ms 超时。 |
| `src/main/drivers/max7456.h` | 声明 `max7456IsDevicePresent()`。 |
| `src/main/io/displayport_max7456.c` | `max7456DisplayPortInit()` 在芯片不存在时返回 `NULL`，`osdInit(NULL)` 会安全跳过 OSD。 |

设计目标：**保留 OSD 功能**。焊接了 AT7456E 的板子（如 OpenblF405MINI）仍可正常初始化 OSD；未焊接的 RGT6 自动跳过，不影响启动和 MSP。

## 应用方法

按相同相对路径覆盖到 INAV 9.0.1 源码树：

```
patches/drivers/max7456.c            -> src/main/drivers/max7456.c
patches/drivers/max7456.h            -> src/main/drivers/max7456.h
patches/io/displayport_max7456.c     -> src/main/io/displayport_max7456.c
```

## 验证

烧录后：

- INAV Configurator 9.0.1 能正常连接（MSP 响应）；
- 未焊接 OSD 的板子不会尝试绘制 OSD；
- 已焊接 AT7456E 的板子 OSD 功能不受影响。

## 注意

这是 INAV 公共驱动的修改，升级 INAV 时会被覆盖；升级后需要重新应用本目录补丁。
