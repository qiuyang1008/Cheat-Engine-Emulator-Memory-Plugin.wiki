# 开发者指南

[English](Developer-Guide) | 简体中文

本栏目面向希望新增模拟器支持、翻译界面、理解核心实现，或参与缺陷修复与文档完善的开发者。

## 开发者文档

| 页面 | 内容 |
|---|---|
| [内部架构概览](Architecture-Overview) | 核心组件、启动流程、进程识别、映射生命周期及清理机制 |
| [适配器开发](Adapter-Development) | 适配器加载、必需回调、区域记录、扫描配置和测试 |
| [语言包开发](Language-Pack-Development) | Lua 语言包结构、自动识别、回退机制和验证 |
| [贡献指南](Contributing-Guide) | Issue 反馈、开发流程、Pull Request、测试要求及开源协议 |

## 仓库目录结构

安装文件位于 Cheat Engine 的 `autorun/` 目录：

```text
autorun/
├── emurpm.lua
└── emurpm/
    ├── updater.lua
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

## 扩展入口概览

- **模拟器适配器：** 核心会动态发现 `autorun/emurpm/adapters/` 下的 Lua 文件。当前源码要求提供 `match`、`start`、`stop`、`scanOnce` 四个函数，详见[适配器开发](Adapter-Development)。
- **语言包：** `autorun/emurpm/lang/` 下的 Lua 文件需要返回包含 `code` 和 `strings` 的表，详见[语言包开发](Language-Pack-Development)。
- **外部映射变量：** 已公开的全局变量包括 `EmuBase`、`EmuAddr`、`EmuSize`、`EmuNote`，多个区域可使用带编号的变量。
- **外部映射提交入口：** 核心包含 `emurpm.applyGlobals(regionCount, opts)`。使用时应先核对当前实现，不要仅凭函数名推断调用细节或返回值。
- **更新清单：** 根目录 `manifest.txt` 使用 `relative_path_under_autorun|version|category` 格式，类别为 `core`、`lang`、`adapter`。

## 接口稳定性说明

以上扩展入口说明的是当前仓库的实现方式，不代表项目已经发布独立、带版本号的 SDK。开发时应以目标核心版本中的实际回调签名和辅助函数行为为准。Wiki 与源码出现差异时，应以公开源码为权威依据。

## 开源协议与致谢

EmuRPM 基于 GPL-3.0 协议发布。README 说明，核心 API Hook 基础建立在 Cheat Engine 作者 Dark Byte 的原版 `emurpm.lua` 之上，并进行了大幅重构和扩展。

相关页面：[已支持模拟器](Supported-Emulators) · [故障排查](Troubleshooting) · [项目仓库](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin)
