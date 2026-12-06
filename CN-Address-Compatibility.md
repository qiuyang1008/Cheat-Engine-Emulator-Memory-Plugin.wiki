# 地址兼容性

[English](Address-Compatibility) | **简体中文**

EmuRPM 将选定的模拟器内存映射到游戏机原生 Guest 地址区间。这样，用户可以在 Cheat Engine 中使用熟悉的游戏机地址；在地址布局一致的情况下，也可以与既有金手指工作流中的地址进行对照或复用。

## 地址布局兼容范围

README 明确列出了以下常见地址体系的映射支持：

| 生态 / 格式 | EmuRPM 支持内容 |
|---|---|
| Atmosphère（Nintendo Switch） | `[040]`、`[041]`、`[042]` 地址布局 |
| CWCheat（PSP） | 面向 CWCheat 的地址使用；PPSSPP 还注册 `CW` / `CWBase` 别名 |
| ARDS 风格（Nintendo DS） | 地址布局映射 |
| PAR 风格（SNES） | PAR 风格地址范围 |

以上指的是地址布局兼容。

## 不代表什么

EmuRPM **不会自动把所有金手指代码格式转换为 Cheat Engine 表格语法**。它不会自动翻译各种格式专属的：

- 命令及写入操作。
- 条件代码。
- 按键激活规则。
- 加密或解密机制。
- 代码处理器或执行语义。

一条金手指代码可能包含原始内存地址以外的逻辑。映射地址区间并不等于复现这些逻辑。

## Guest 与 Host 符号

对于采用 Guest 原生地址映射的适配器，项目会在适用时注册 Guest 地址符号及对应的 Host 地址符号。

例如：

- `NsMain`：Switch 主区域的 Guest 地址。
- `NsMainHost`：模拟器进程中承载该区域的 Host 地址。

具体符号取决于适配器和当前可用区域。

## Mesen 的特殊情况

为兼容既有 `.ct` 表，Mesen 有意保留 `SnesWRAM`、`GameRAM` 等 Host 地址符号约定。不要假设所有适配器都遵循相同的符号地址规则。

## 推荐使用流程

1. 确认参考金手指或表格所使用的地址格式。
2. 确认对应模拟器适配器提供兼容区域。
3. 在 **Configure Memory Mapping** 中检查区域和符号。
4. 仅在确认地址布局兼容时，才在 CE 中使用对应 Guest 地址。
5. 将条件、命令、加密及代码处理器视为独立的格式专属逻辑。

相关页面：[已支持模拟器](CN-Supported-Emulators) · [内存映射](CN-Memory-Mapping) · [内存扫描与数值类型](CN-Scanning-and-Value-Types)
