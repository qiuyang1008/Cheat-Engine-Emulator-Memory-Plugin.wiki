# API 与全局变量

[English](API-and-Global-Variables) | **简体中文**

本页根据 v3.0.0 源码说明适配器约定和旧版全局变量兼容入口。EmuRPM 没有发布单独版本化且承诺兼容的 SDK；使用这些名称或签名前，应检查目标版本源码。

## 适配器集成约定

内置适配器返回一个包含唯一 `id` 以及必需 `match`、`start`、`stop`、`scanOnce` 回调的表。加载器会校验并注册返回值，适配器文件不需要自行调用 `emurpm.registerAdapter()`。

内置适配器使用的主要区域同步函数：

```lua
emurpm.syncAdapterRegions(adapter, regionList, scanOpts, previewOnly)
```

区域记录可包含以下字段：

| 字段 | 含义 |
|---|---|
| `base` | 模拟器进程中的 Host 基址；必须通过 `emurpm.isValidPtr` 校验。 |
| `addr` | Guest 虚拟起始地址；默认值为 `0`。 |
| `size` | 区域字节数；省略时交由映射器处理为无限范围模式。若提供数值，则必须大于 0。 |
| `note` | 显示备注，可选。`noteKey`、`noteFallback`、`noteArgs` 可用于翻译适配器备注。 |
| `enable` | 初始行状态；除非显式设为 `false`，否则默认为启用。 |

该函数最多接受核心硬上限 128 个区域。`previewOnly = true` 只填充映射界面供用户检查；`false` 会应用适配器区域。当前返回值是接受的记录数量。

当前扫描配置键包括 `type3B`、`be2`、`be3`、`be4`、`floatBE`、`doubleBE`、`noFastScan` 和 `ptrMode`。前六个数值类型选项启用对应自定义类型；`noFastScan` 请求启用 Fast Scan 守护；`ptrMode` 使用 `0` 到 `3`，用户选择可以覆盖适配器模式。回调约定见[适配器开发](CN-Adapter-Development)。

适配器还会使用 `emurpm.withNativeMemory(callback)`、`emurpm.isValidPtr(address, is64)`、`emurpm.regSym(name, address)`、`emurpm.onAdapterGameClosed(adapter)` 及 `emurpm.T(...)` / `emurpm.TF(...)` 本地化辅助函数。`withNativeMemory` 仅允许在 CE 主线程调用。这些都是当前源码约定，不是稳定的 ABI/API 承诺。

`emurpm.applyGlobals(regionCount, opts)` 是为填充下述全局变量的旧脚本保留的兼容入口，会把变量内容送入映射表单并应用映射；正常适配器开发不需要使用它。由于该函数会修改 UI 和映射状态，应在 CE 线程调用。

## 旧版区域全局变量

`N` 为从 1 开始的槽位编号。当前界面初始有 12 行，可扩展至 128 行。

| 全局变量 | 含义 |
|---|---|
| `EmuBase1..N` | 模拟器进程中的 Host 基址。 |
| `EmuAddr1..N` | Guest 虚拟起始地址。 |
| `EmuSize1..N` | 区域大小。 |
| `EmuNote1..N` | 映射界面中显示的区域标签。 |
| `EmuEnable1..N` | 可选布尔启用标志；未设置时，有基址的行默认为启用。 |

不要混用 `EmuBaseN`（Host）和 `EmuAddrN`（Guest）。这些全局变量是既有兼容桥；新增适配器应通过 `syncAdapterRegions` 提交结构化区域记录。

## 旧版扫描和指针全局变量

存在时，以下布尔值会设置映射界面中的对应选项：

| 全局变量 | 选项 |
|---|---|
| `EmuType3B` | `3 Bytes` |
| `EmuTypeBE2` | `2 Byte Big Endian` |
| `EmuTypeBE3` | `3 Byte Big Endian` |
| `EmuTypeBE4` | `4 Byte Big Endian` |
| `EmuTypeFBE` | `Float Big Endian` |
| `EmuTypeDBE` | `Double Big Endian` |
| `EmuNoFastScan` | `Disable Fast Scan` |

`EmuPtrMode` 可提供适配器指针模式：`0` = Off，`1` = 32-bit LE，`2` = 32-bit MIPS LE (Mirror)，`3` = 32-bit Big Endian。用户选择非 Auto 时优先使用用户选择。32 位模式适用于相应 Guest 地址布局，不会改变 64 位 Host 进程指针的宽度。

## 地址与内存行为

Guest 虚拟地址标识游戏机侧的地址偏移；Host 地址标识模拟器进程中的内存区域。适配器负责判定两者的关系；熟悉的 Guest 地址本身不能证明 Host 映射有效。

钩子会把 Cheat Engine 的 `ReadProcessMemory`、`WriteProcessMemory` 和 `VirtualQueryEx` 操作路由到当前区域表。区域边界和当前进程内存属性仍然适用。带条件的 64 位只读页面写入路径可能报告保护属性恢复错误，直接写入也可能绕过模拟器/GPU 状态追踪。CE 写入成功不能证明受保护页面或游戏画面状态已安全更新。

## 相关参考

- [内部架构概览](CN-Architecture-Overview)
- [适配器开发](CN-Adapter-Development)
- [内存映射](CN-Memory-Mapping)
- [内存扫描与数值类型](CN-Scanning-and-Value-Types)
- [源码 Tag `v3.0.0`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0)
