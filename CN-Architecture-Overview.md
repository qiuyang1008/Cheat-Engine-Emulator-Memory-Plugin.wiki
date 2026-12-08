# 内部架构概览

[English](Architecture-Overview) | **简体中文**

本页依据 Git Tag [`v3.0.0`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0) 说明当前实现。核心由按顺序加载的 Lua 模块组成；`autorun/emurpm.lua` 是入口和加载器。

## 项目目录

```text
Cheat Engine/autorun/
├── emurpm.lua
└── emurpm/
    ├── updater.lua                 # 可选更新器（v2.0.0）
    ├── core/
    │   ├── i18n.lua
    │   ├── hooks.lua
    │   ├── types.lua
    │   ├── mapper.lua
    │   └── ui.lua
    ├── lang/
    │   ├── en.lua
    │   └── zh_cn.lua
    └── adapters/
        ├── azahar.lua
        ├── eden.lua
        ├── melonds.lua
        ├── mesen.lua
        ├── ppsspp.lua
        ├── ryubing.lua
        └── snes9x.lua
```

## 模块职责

| 组件 | v3.0.0 中的职责 |
|---|---|
| `emurpm.lua` | 创建共享运行状态和路径，准备内部模块上下文，按顺序加载五个核心模块，然后启动插件。 |
| `core/i18n.lua` | 发现语言包、选择语言、提供 `T` / `TF` 翻译辅助函数及日志功能。 |
| `core/hooks.lua` | 管理原生内存辅助机制及 Cheat Engine 的 `ReadProcessMemory`、`WriteProcessMemory`、`VirtualQueryEx` 钩子，包括 Guest 到 Host 的区域路由和按线程生效的原生内存旁路。 |
| `core/types.lua` | 注册和卸载六种可选自定义数值类型；管理 Fast Scan 守护及可恢复的 `All` 搜索扩展和启动恢复状态。 |
| `core/mapper.lua` | 解析映射字段、校验和仲裁 Guest 区域、解析指针模式、同步适配器，以及应用或还原映射。 |
| `core/ui.lua` | 创建映射与 About 窗口、菜单、保存方案、适配器和进程生命周期处理，以及插件重载入口。 |
| `adapters/*.lua` | 识别各模拟器运行时状态、发现 Guest/Host 区域并提供扫描配置默认值。 |
| `lang/*.lua` | 英文和简体中文语言包。 |
| `updater.lua` | 可选更新检查、下载、文件验证、安装，以及重启或重载处理。 |

## 加载与初始化

入口按固定顺序加载模块。模块共享 `emurpm` 命名空间及由入口准备的内部 `emurpm._ctx` 表。加载顺序属于当前实现的一部分；不能仅根据目录结构随意调整顺序。

```mermaid
flowchart TD
    A[autorun/emurpm.lua] --> B[core/i18n.lua]
    B --> C[core/hooks.lua]
    C --> D[core/types.lua]
    D --> E[core/mapper.lua]
    E --> F[core/ui.lua]
    F --> G[加载语言包并解析当前语言]
    G --> H[创建映射界面并读取偏好]
    H --> I[必要时恢复已保存的 All 搜索设置]
    I --> J[发现并加载适配器]
    J --> K[加载可选更新器]
    K --> L[创建菜单并应用翻译]
    L --> M[处理当前进程状态]
    M --> N[可选的启动更新检查]
```

语言文件从 `emurpm/lang/` 动态发现，适配器文件从 `emurpm/adapters/` 动态发现。加载器会检查返回的语言包和适配器表，并在诊断信息中记录加载错误。

## 适配器发现与映射流程

核心先使用 `match(procKey, is64, nil)` 调用各适配器。没有适配器匹配时，核心枚举进程模块，并使用小写模块名集合再次调用 `match`。已注册适配器按 `priority` 和名称排序。进程名称匹配本身不能证明游戏内存布局已经就绪。

适配器发现并校验 Host 区域，再通过 `emurpm.syncAdapterRegions(...)` 提交区域记录和扫描配置。映射器会校验记录、处理 Guest 地址冲突并应用通过检查的行。配置界面默认有 12 行，可扩展至 128 行；容量上限不代表所有提交的行都会通过校验或成功映射。

映射器区分 Guest 虚拟地址和 Host 进程地址：前者用于映射后的 CE 视图，后者指向模拟器进程中的实际内存。可选区域会随游戏和模拟器构建版本变化。

## Cheat Engine 钩子与限制

底层 API 钩子由 `hooks.lua` 管理。适配器不应自行安装或替换这些钩子。钩子根据当前区域表路由相关读取、写入和查询。64 位只读页面写入路径带有条件限制，并会记录保护属性恢复失败；它不保证受保护页面都能被安全修改。外部写入还可能绕过 GPU 脏页追踪等模拟器内部维护，因此写入成功不一定会刷新游戏画面。

`withNativeMemory(callback)` 可在需要未虚拟化进程视图时临时请求 CE 原生内存行为。该辅助函数仅允许在 CE 主线程调用，也不是通用同步原语。这不代表所有插件回调或自定义数值类型都是线程安全的。

## 重载与重启

About 窗口中的 **Reload Plugins** 会重载语言包、适配器和可选更新器，然后刷新翻译及进程状态。它不会重载核心模块或正在运行的底层钩子。修改 `emurpm.lua` 或 `emurpm/core/` 中的文件后，应完整重启 Cheat Engine。

更新器也采用相同区分：适配器和语言包更新在适用时可热重载；入口文件、核心模块或更新器本身更新后会提示重启 Cheat Engine。详见[更新器指南](CN-Updater-Guide)。

## 扩展边界

适配器表和区域同步约定是内置适配器当前使用的集成方式，但不是单独版本化的 SDK。`emurpm._ctx`、大多数核心函数、界面字段和运行状态属于实现细节。依赖这些内容前，应检查目标 Tag 的源码；另见[适配器开发](CN-Adapter-Development)、[核心模块开发](CN-Core-Module-Development)和[API 与全局变量](CN-API-and-Global-Variables)。

## 源码参考

- [`autorun/emurpm.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm.lua)
- [核心模块](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0/autorun/emurpm/core)
- [适配器](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0/autorun/emurpm/adapters)
- [`updater.lua` 与 `manifest.txt`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)

相关页面：[开发者指南](CN-Developer-Guide) · [适配器开发](CN-Adapter-Development) · [语言包开发](CN-Language-Pack-Development)
