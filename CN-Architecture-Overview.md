# 内部架构概览

[English](Architecture-Overview) | 简体中文

本页说明 EmuRPM 当前版本的实现架构，依据仓库 `main` 分支及核心脚本 **2.1.0** 编写。后续版本可能调整目录、内部流程和扩展接口。

## 1. 仓库目录结构

```text
autorun/
├── emurpm.lua                 # 核心引擎、界面、内存映射与生命周期
└── emurpm/
    ├── updater.lua            # 可选更新器模块
    ├── lang/
    │   ├── en.lua             # 英文语言包及回退基线
    │   └── zh_cn.lua          # 简体中文语言包
    └── adapters/
        ├── azahar.lua
        ├── eden.lua
        ├── melonds.lua
        ├── mesen.lua
        ├── ppsspp.lua
        ├── ryubing.lua
        └── snes9x.lua

manifest.txt                   # 增量更新清单
```

各文件职责如下：

| 组件 | 主要职责 |
|---|---|
| `emurpm.lua` | 初始化插件、构建界面、加载扩展、识别当前进程、调度适配器，以及安装/恢复内存映射层 |
| `adapters/*.lua` | 各模拟器的进程匹配、内存识别、区域校验、符号管理和游戏生命周期处理 |
| `lang/*.lua` | 界面翻译及语言元数据 |
| `updater.lua` | 可选更新功能；文件存在时才尝试加载 |
| `manifest.txt` | 列出发布文件、组件版本及类别 |

## 2. 启动流程

核心脚本启动时，大体按以下顺序执行：

1. 解析 Cheat Engine 的 `autorun` 目录及 EmuRPM 子目录。
2. 加载 `emurpm/lang/*.lua` 中的语言包。
3. 读取用户配置并构建映射配置窗口。
4. 加载 `emurpm/adapters/*.lua` 中的适配器。
5. 尝试加载可选更新器。
6. 构建主菜单、应用界面翻译，并检查当前已附加的进程。

核心程序会扫描目录中的 Lua 文件，并将其作为模块执行。语言文件必须返回符合要求的语言表；适配器文件必须返回通过核心注册校验的适配器表。

## 3. 适配器发现与进程匹配

核心程序加载适配器文件并注册返回的表。当前注册机制要求适配器提供四个函数：

- `match(procKey, is64, modSet)`
- `start()`
- `stop()`
- `scanOnce(previewOnly)`

可选元数据包括 `name`、`version` 和 `priority`。缺少时核心会设置默认值。适配器按 `priority` 从小到大排序；优先级相同则按名称排序。

进程匹配分两轮执行：

1. 第一轮根据进程标识和目标位数调用适配器的 `match`，此时不提供模块集合。
2. 如果未匹配，再枚举进程模块，并将小写模块名集合传给各适配器的 `match`。

第二轮有助于识别进程名称与常见名称不同的模拟器，或通过模块暴露核心实现的模拟器。适配器应避免使用过于宽泛的匹配条件，以免误认无关进程。

## 4. 内存识别与映射流程

典型适配器按以下步骤工作：

1. 识别模拟器进程，并判断游戏是否已加载。
2. 读取模拟器专属运行时结构，或查询受支持的 API。
3. 校验候选 Host 地址、区域大小及区域之间的关系。
4. 将识别结果整理为 Guest/Host 映射区域列表。
5. 调用 `emurpm.syncAdapterRegions(...)` 提交区域。

当前区域记录字段如下：

| 字段 | 含义 | 默认值与校验 |
|---|---|---|
| `base` | Host 起始地址 | 必填；必须通过 `emurpm.isValidPtr` 校验 |
| `addr` | Guest 虚拟起始地址 | 默认 `0` |
| `size` | 区域字节数 | `nil` 表示使用映射器的无限范围处理规则；填写时必须为正数 |
| `note` | 区域说明 | 默认空字符串 |
| `enable` | 是否启用该区域 | 默认 `true`；只有明确设置为 `false` 才禁用 |

当前 `syncAdapterRegions` 最多接收 `HARD_MAX_REGIONS`（128）个区域。无效 Host 地址以及不合法的显式区域大小会被跳过。该函数也会把适配器的扫描配置传递给核心程序。

`previewOnly = true` 时，核心仅将识别结果填入配置窗口供用户检查，不立即启用映射；为 `false` 时，核心应用映射配置并将其与当前适配器关联。

## 5. Cheat Engine 集成

有效映射应用后，核心程序安装内存映射层，使 Cheat Engine 能使用 Guest 地址访问适配器提供的 Host 内存区域。映射层负责处理相关内存读取、写入及查询操作。

核心程序还负责恢复 Cheat Engine 的原生内存行为，尤其是在以下场景：

- 用户恢复原生内存模式；
- 当前附加进程切换或关闭；
- 适配器停止或被替换；
- 插件重新加载。

适配器不应自行替换或操纵核心 API Hook。应调用映射辅助函数，并由核心统一管理 Hook 生命周期。

## 6. 运行状态

当前核心使用以下 `runMode` 状态值：

| 状态 | 含义 |
|---|---|
| `idle` | 当前没有激活的映射流程 |
| `adapter_wait` | 已匹配适配器并进入监听，等待游戏或可用的游戏内存布局 |
| `adapter_active` | 适配器识别的区域正在映射 |
| `adapter_manual` | 用户手动修改了适配器提供的配置，后台自动同步暂停 |
| `manual_active` | 当前启用的是手动映射，未由适配器自动寻址驱动 |

这些名称属于当前实现状态，并不是单独承诺兼容的公共状态机 API。阅读核心代码和日志时可用作参考。

## 7. 游戏关闭及进程切换清理

游戏关闭时，适配器应清除自身缓存的地址和已注册符号，然后调用：

```lua
emurpm.onAdapterGameClosed(adapter)
```

核心程序会清理 EmuRPM 映射全局变量和配置窗口，恢复原生内存模式，同时保留适配器监听状态，并将界面切换回等待状态。

当附加进程发生变化时，核心会执行更全面的清理：移除映射 Hook、恢复原生行为、停止当前适配器、清除映射变量，再识别新进程。游戏或进程切换后，不应继续使用此前缓存的 Host 地址。

## 8. 公共辅助函数与扩展边界

当前核心向内置适配器提供的辅助函数包括：

- `emurpm.isValidPtr(addr, is64)`
- `emurpm.alignUp(value, alignment)`
- `emurpm.readSignedInt32(address)`
- `emurpm.readU32FromBytes(bytes, index)`
- `emurpm.readU64FromBytes(bytes, index)`
- `emurpm.regSym(name, address)`
- `emurpm.withNativeMemory(callback)`
- `emurpm.syncAdapterRegions(adapter, regions, scanOpts, previewOnly)`
- `emurpm.onAdapterGameClosed(adapter)`
- `emurpm.T(key, ...)` 和 `emurpm.TF(key, fallbackEn, ...)`

这些名称和参数以当前源码为准，并非独立发布、带有版本承诺的 SDK。使用前应先检查目标核心版本中的具体实现。

## 9. 源码参考

- [核心引擎：`autorun/emurpm.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/autorun/emurpm.lua)
- [适配器示例：Eden](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/autorun/emurpm/adapters/eden.lua)
- [英文语言包](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/autorun/emurpm/lang/en.lua)
- [更新清单](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/manifest.txt)

相关页面：[开发者指南](Developer-Guide) · [适配器开发](Adapter-Development) · [语言包开发](Language-Pack-Development) · [贡献指南](Contributing-Guide)
