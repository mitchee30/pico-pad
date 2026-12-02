# Pico Pad

用 Raspberry Pi Pico 自己做一个 USB 游戏手柄，再写一个网页小游戏用它来玩。手柄不只是输入：游戏会把"漏接了""得分了"这些事件发回手柄，让它震动、亮灯、显示分数。

(English: a DIY USB gamepad on a Raspberry Pi Pico running CircuitPython, plus a browser game. The Pico shows up as a normal HID gamepad, and a second USB serial channel carries game events back to it for rumble, lights and a score display.)

现在做到 M1（读摇杆和按键），后面的计划在 [docs/BACKLOG.md](docs/BACKLOG.md)。

## 思路

一根 USB 线上走两个通道：

- HID 手柄：Pico → 电脑。即插即用，不用装驱动，网页用 Gamepad API 读，别的游戏也认。
- USB 串口：电脑 → Pico。网页用 Web Serial 发一行一行的文本指令，比如 `V 200` 震动 200 毫秒。协议在 [docs/protocol.md](docs/protocol.md)。

固件用 CircuitPython，因为它自带 `usb_hid`、`usb_cdc` 和 `keypad`，改完保存就能跑。游戏用原生 JS + Canvas，不用构建工具，可以直接放 GitHub Pages。

## 上手（M1）

1. Pico 插进 PicoBlock 扩展板中间的黑色排母，按 [hardware/README.md](hardware/README.md) 接摇杆和 4 个方向键，一共 9 根线。摇杆接 3.3V，别接 5V。
2. 按 [firmware/README.md](firmware/README.md) 刷 CircuitPython。
3. 复制固件：
   ```bash
   cd firmware
   chmod +x deploy.sh
   ./deploy.sh
   ```
4. 打开串口（Thonny、Mu 或者 `screen`），推摇杆、按按键，应该能看到实时读数。

`game/tester.html` 是手柄测试页，用任何手柄都能先试。

## 目录

```
firmware/    CircuitPython 固件（config.py 引脚和参数，code.py 主程序，deploy.sh）
game/        网页端（tester.html 手柄测试页）
hardware/    接线、零件清单、引脚表、电路
docs/        BACKLOG.md 路线图，protocol.md 串口协议
```

## License

[MIT](LICENSE)
