# melonDS 适配器

[English](melonDS) | **简体中文**

## 目标平台

Nintendo DS / DSi (32-bit ARM Guest)

## 运行时识别方式

校验 NDS 头部字段、ARM9 入口点与候选 RAM 区域之间的关系，并处理模拟器统一内存池布局。

## 文档确认的映射区域

`MainRAM (0x02000000)`，以及可选的 `SharedWRAM`、`ARM7WRAM`、`DTCM`、`CartROM`；还可能识别 DSi 相关内存布局。

## 适配器说明

文档列出的主 Guest RAM 起始地址为 `0x02000000`。可选区域取决于当前游戏和模拟器内存布局。

## 使用步骤

1. 启动 melonDS 并载入目标游戏。
2. 在 Cheat Engine 中附加 melonDS 进程。
3. 当适配器显示就绪时，选择 **Emulator Memory → Apply Emu Mapping [Ready: melonDS]**。
4. 打开 **Configure Memory Mapping**，确认目标区域已识别并启用。
5. 在 Cheat Engine 中使用映射后的地址。

适配器会周期性检查当前进程。游戏切换或内存布局变化时，映射可能重新构建。具体区域是否可用，可能因游戏和模拟器构建版本而异。

## 符号与地址规则

对于采用 Guest 原生映射的适配器，可能同时提供 Guest 和 Host 地址符号。请以当前适配器实际显示的符号为准，不要假定所有可选区域始终存在。

地址布局兼容与金手指命令转换的区别，参见 [地址兼容性](CN-Address-Compatibility)。

## v3.0.0 扫描配置默认值

| 设置项 | 适配器默认值 |
|---|---|
| 32-bit Pointer Mode | 32-bit LE |
| 3 Bytes | 禁用 |
| Disable Fast Scan | 适配器配置不请求禁用 |

内置配置也不会启用大端或浮点自定义类型。这些只是默认值，实际结果仍受用户设置和已识别区域影响。

源码：[v3.0.0 melonDS 适配器](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/melonds.lua)。

## 相关页面

[已支持模拟器](CN-Supported-Emulators) · [内存映射](CN-Memory-Mapping) · [故障排查](CN-Troubleshooting)
