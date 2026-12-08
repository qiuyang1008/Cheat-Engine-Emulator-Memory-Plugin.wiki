# 开发者指南

[English](Developer-Guide) | **简体中文**

本指南为基于 v3.0.0 源码开展开发的贡献者提供入口，概述模块结构并链接到更具体的扩展说明。

## 仓库目录

```text
autorun/
├── emurpm.lua                 # 入口及有序核心加载器
└── emurpm/
    ├── core/                  # i18n、hooks、types、mapper、ui
    ├── adapters/              # 内置模拟器适配器
    ├── lang/                  # 英文和简体中文语言包
    └── updater.lua            # 可选更新器
manifest.txt                   # 更新器使用的文件版本、类别和 SHA-256
```

启动顺序和架构见[内部架构概览](CN-Architecture-Overview)；模块职责与生命周期边界见[核心模块开发](CN-Core-Module-Development)。

## 初始化与生命周期

入口依次加载 `i18n.lua`、`hooks.lua`、`types.lua`、`mapper.lua` 和 `ui.lua`。五个模块全部加载后，入口加载语言包、解析当前语言、创建映射界面、读取偏好、按需恢复之前保存的 `All` 扫描设置、发现适配器、加载可选更新器、创建菜单、应用翻译并处理当前进程。

适配器从 `autorun/emurpm/adapters/` 动态发现，语言包从 `autorun/emurpm/lang/` 动态发现。适配器文件返回的表会由加载器校验并注册；适配器不需要自行调用 `emurpm.registerAdapter()`。

自定义数值类型注册及 Fast Scan 守护属于 `core/types.lua`。底层内存钩子由 `core/hooks.lua` 管理。不要将钩子所有权转给适配器，也不要把核心钩子模块当成可重载插件。

## 扩展入口与兼容性

| 扩展类型 | 当前约定 | 参考 |
|---|---|---|
| 模拟器适配器 | 返回包含唯一 `id` 和必需回调的适配器表；使用当前映射器辅助函数提交区域和扫描选项。 | [适配器开发](CN-Adapter-Development) |
| 语言包 | 返回包含语言 `code` 和 `strings` 的表；代码支持默认值的其他字段可选。 | [语言包开发](CN-Language-Pack-Development) |
| 旧脚本 | 现有 `EmuBase*`、`EmuAddr*`、数值类型及扫描全局变量通过兼容路径读取。 | [API 与全局变量](CN-API-and-Global-Variables) |

这些是源码层面的集成约定，不是单独版本化的 SDK。核心函数、UI 控件字段、`emurpm._ctx` 和运行状态都可能调整。依赖名称或签名之前，请检查 v3.0.0 对应源码。

## 诊断与贡献流程

复现适配器或映射问题时，可在 **About & Updates → Enable Debug Log** 中启用调试日志。记录准确的模拟器构建版本、Cheat Engine 版本及位数、游戏状态、映射行和相关日志片段；不要附带无关的个人路径。

修改前先阅读对应模块和一个相近的内置实现。发布文件变化时，应使版本值与 `manifest.txt` 保持一致；清单记录每个发布 Lua 文件的版本、类别和 SHA-256。贡献时遵循[贡献指南](CN-Contributing-Guide)中的仓库流程及许可证要求。

适配器或语言包在适用时可以使用 **Reload Plugins** 重载。修改 `emurpm.lua`、`emurpm/core/*.lua` 或更新器后，需要完整重启 Cheat Engine。文档修改应同步维护中英文对应页。

## 延伸阅读

- [内部架构概览](CN-Architecture-Overview)
- [核心模块开发](CN-Core-Module-Development)
- [适配器开发](CN-Adapter-Development)
- [语言包开发](CN-Language-Pack-Development)
- [API 与全局变量](CN-API-and-Global-Variables)
- [更新器指南](CN-Updater-Guide)
- [贡献指南](CN-Contributing-Guide)

**源码基线：** [Git Tag `v3.0.0`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0)。
