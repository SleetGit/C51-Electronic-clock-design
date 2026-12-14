# C51 电子时钟

STC89C52RC 驱动 LCD1602 显示日期、星期和时间。通过七个按键可以校时、设置闹钟和切换 12/24 小时制。整点报时由串口语音模块完成。

[主程序](src/main.c) · [显示驱动](src/LCD1602.c) · [按键处理](src/MatrixKey.c) · [串口语音](src/SpeechDriven.c) · [仿真工程](proteus/New%20Project.pdsprj)

## 功能与实现

| 功能 | 实现位置 |
| --- | --- |
| 计时与日历 | `Timer0_Rountine()` 提供时基，`Calendar()` 处理进位，`GetWeekday()` 计算星期 |
| 日期与时间显示 | `Main_ShowData()` 刷新主界面，支持 12/24 小时制 |
| 菜单与校时 | `KeyLogic()` 处理确认、菜单、加、减、左移、右移和时制切换 |
| 闹钟 | `SetAlarm_ShowData()` 显示设置，`AlarmState()` 检查触发条件 |
| 整点语音 | `TelTime()` 在 08:00 到 22:00 的每个整点按当前时制发送报时数据 |

## 构建与仿真

工程使用 [PlatformIO 配置](platformio.ini) 中的 `STC89C52RC` 环境，平台为 `intel_mcs51`，编译器为 SDCC。

```sh
git clone https://github.com/SleetGit/C51-Electronic-clock-design.git
cd C51-Electronic-clock-design
```

先检查 `platformio.ini` 的 `lib_deps`。其中两项使用原开发机上的绝对路径，换电脑后需要按本机 SDCC 安装位置调整。然后在项目根目录构建。

```sh
pio run -e STC89C52RC
```

在 Proteus 中打开 [New Project.pdsprj](proteus/New%20Project.pdsprj)，将单片机的 **Program File** 指向本次生成的 `.pio/build/STC89C52RC/firmware.hex`。启动仿真后，依次检查秒数递增、时制切换和闹钟触发。语音功能可通过虚拟串口观察报时数据。

## 硬件与源码

| 外设 | 说明 |
| --- | --- |
| LCD1602 | 8 位并口，显示日期和时间 |
| 七个按键 | 菜单操作与数值调整 |
| 有源蜂鸣器 | 闹钟提醒 |
| 串口语音模块 | 整点报时 |

程序和驱动实现在 [src](src/)，对应的头文件在 [include](include/)。
