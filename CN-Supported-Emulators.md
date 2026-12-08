# 已支持模拟器

[English](Supported-Emulators) | **简体中文**

当前仓库包含七个模拟器适配器。具体可用区域取决于正在运行的游戏、模拟器构建版本及实际识别到的内存布局。

| 模拟器 | 平台 | 主要区域 / 说明 |
|---|---|---|
| [Eden](CN-Eden) | Nintendo Switch | `NsMain`、堆和别名区域；可选 SubSDK 模块。 |
| [Ryubing](CN-Ryubing) | Nintendo Switch | `NsMain`、堆和别名区域；可选 SubSDK 模块。 |
| [Azahar](CN-Azahar) | Nintendo 3DS | `CtrCode`、`CtrHeap`、`CtrLinear`；可选 CRO 区域。 |
| [melonDS](CN-melonDS) | Nintendo DS / DSi | 主 RAM、Shared WRAM、ARM7 WRAM、DTCM、卡带 ROM，以及识别到的 DSi 相关布局。 |
| [PPSSPP](CN-PPSSPP) | PlayStation Portable | User RAM；可选 Kernel RAM 和 Scratchpad；CWCheat 别名。 |
| [Snes9x](CN-Snes9x) | Super Nintendo / SFC | WRAM、可选 SA-1/SuperFX 内存、存档/扩展 RAM、ROM 及受支持协处理器区域。 |
| [Mesen](CN-Mesen) | 多种 8/16 位主机 | 当前主机核心对应的内存区域和符号；为兼容旧表保留 Host 地址符号约定。 |

## v3.0.0 适配器扫描配置默认值

| 适配器 | 指针模式 | `3 Bytes` | Disable Fast Scan |
|---|---|---:|---|
| Eden | Off | 否 | 未请求禁用 |
| Ryubing | Off | 否 | 未请求禁用 |
| Azahar | 32-bit LE | 否 | 未请求禁用 |
| melonDS | 32-bit LE | 否 | 未请求禁用 |
| PPSSPP | 32-bit MIPS LE (Mirror) | 否 | 未请求禁用 |
| Snes9x | Off | 是 | 是 |
| Mesen | Off；GBA 核心为 32-bit LE | 是 | 是 |

内置配置不会启用 `2/3/4 Byte Big Endian`、`Float Big Endian` 和 `Double Big Endian`。“未请求禁用”表示适配器没有请求 EmuRPM 关闭 Fast Scan，不代表强制 CE 控件保持开启。用户设置可以改变实际生效值。详情见各适配器页面。

## 识别与维护机制

每个适配器都使用对应模拟器的专属识别依据，而不是依赖一种通用特征。不同适配器可能使用模块元数据、页表特征、导出 API、可执行文件头、运行时内存表或内存区域拓扑。

适配器在运行期间还会重新校验进程。游戏关闭时，会清理过期游戏符号和映射状态；检测到新游戏或内存布局发生变化时，可以重新构建映射。

## 重要兼容性说明

- 支持某个模拟器名称，不代表保证兼容该模拟器的所有版本或分支。
- 可选区域并非每款游戏都存在。
- 上游大幅调整内部内存结构时，可能需要更新适配器。
- Mesen 的符号地址规则与其他采用 Guest 原生映射的适配器不同。

每个模拟器的独立页面列出了当前文档确认的识别方式和区域名称。
