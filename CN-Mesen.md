# Mesen 适配器

[English](Mesen) | **简体中文**

## 目标平台

NES/FDS, SNES, GBA, GB/GBC, SMS/Game Gear, PCE/CD/Arcade, and WonderSwan cores

## 运行时识别方式

分析 `MesenCore` 内存 API 包装函数/分发代码及运行时内存表，并通过硬件内存尺寸特征校验当前主机核心。

## 文档确认的映射区域

根据平台提供系统 RAM、存档 RAM、ROM 及部分扩展/图形内存。文档列出的示例包括 NES/FDS/MMC5 内存、GB HRAM、SNES SA-1/SuperFX 内存，以及 PCE CD/Arcade Card 内存。

## 适配器说明

为兼容既有 `.ct` 表，Mesen 有意保留 `SnesWRAM`、`GameRAM` 等 Host 地址符号。不要假设它采用其他适配器的 Guest 原生符号规则。

## 使用步骤

1. 启动 Mesen 并载入目标游戏。
2. 在 Cheat Engine 中附加 Mesen 进程。
3. 当适配器显示就绪时，选择 **Emulator Memory → Apply Emu Mapping [Ready: Mesen]**。
4. 打开 **Configure Memory Mapping**，确认目标区域已识别并启用。
5. 在 Cheat Engine 中使用映射后的地址。

适配器会周期性检查当前进程。游戏切换或内存布局变化时，映射可能重新构建。具体区域是否可用，可能因游戏和模拟器构建版本而异。

## 符号与地址规则

对于采用 Guest 原生映射的适配器，可能同时提供 Guest 和 Host 地址符号。请以当前适配器实际显示的符号为准，不要假定所有可选区域始终存在。

地址布局兼容与金手指命令转换的区别，参见 [地址兼容性](CN-Address-Compatibility)。

## v3.0.0 扫描配置默认值

Mesen 活动核心会决定配置：

| 设置项 | 适配器默认值 |
|---|---|
| 3 Bytes | 启用 |
| Disable Fast Scan | 启用 |
| 32-bit Pointer Mode | 所列核心均为 Off；GBA 为 32-bit LE |

内置配置不会启用其他大端或浮点自定义类型。这些只是默认值，实际结果仍受用户设置和已识别区域影响。

源码：[v3.0.0 Mesen 适配器](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/mesen.lua)。

## 相关页面

[已支持模拟器](CN-Supported-Emulators) · [内存映射](CN-Memory-Mapping) · [故障排查](CN-Troubleshooting)
