# Snes9x 适配器

[English](Snes9x) | **简体中文**

## 目标平台

Super Nintendo / SFC (32-bit and 64-bit builds)

## 运行时识别方式

扫描并交叉校验运行时 `Map` / `WriteMap` 结构，并结合 SNES 内存映射及 ROM 头部信息判断。

## 文档确认的映射区域

`SnesWRAM (0x7E0000)`；检测到 SA-1 时使用 `SnesBWRAM (0x400000)`；检测到 SuperFX 时使用 `SnesFxRAM (0x700000)`。还可选映射存档 RAM、ROM 和 CX4/OBC1 协处理器区域。

## 适配器说明

适配器应用 SNES 专用扫描配置，包括 3 Bytes 数值类型和 Fast Scan 处理。

## 使用步骤

1. 启动 Snes9x 并载入目标游戏。
2. 在 Cheat Engine 中附加 Snes9x 进程。
3. 当适配器显示就绪时，选择 **Emulator Memory → Apply Emu Mapping [Ready: Snes9x]**。
4. 打开 **Configure Memory Mapping**，确认目标区域已识别并启用。
5. 在 Cheat Engine 中使用映射后的地址。

适配器会周期性检查当前进程。游戏切换或内存布局变化时，映射可能重新构建。具体区域是否可用，可能因游戏和模拟器构建版本而异。

## 符号与地址规则

对于采用 Guest 原生映射的适配器，可能同时提供 Guest 和 Host 地址符号。请以当前适配器实际显示的符号为准，不要假定所有可选区域始终存在。

地址布局兼容与金手指命令转换的区别，参见 [地址兼容性](CN-Address-Compatibility)。

## v3.0.0 扫描配置默认值

| 设置项 | 适配器默认值 |
|---|---|
| 32-bit Pointer Mode | Off |
| 3 Bytes | 启用 |
| Disable Fast Scan | 启用 |

内置配置不会启用大端或浮点自定义类型。这些只是默认值，实际结果仍受用户设置和已识别区域影响。

源码：[v3.0.0 Snes9x 适配器](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/snes9x.lua)。

## 相关页面

[已支持模拟器](CN-Supported-Emulators) · [内存映射](CN-Memory-Mapping) · [故障排查](CN-Troubleshooting)
