# EmuRPM Wiki

[English](Home) | **简体中文**

欢迎来到 **EmuRPM** 项目文档。EmuRPM 是一套面向 Cheat Engine（CE）的 `autorun` 插件，用于模拟器游戏内存识别及 Guest/Host 地址映射。

EmuRPM 可以识别受支持的模拟器进程，结合模拟器自身的运行时结构定位游戏内存区域，并将选定区域按对应游戏机的原生 Guest 虚拟地址映射到 Cheat Engine。

> 本 Wiki 是[项目 README](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin#readme)的使用文档补充。README 负责介绍项目，Wiki 重点说明安装、操作、映射机制、模拟器适配特点和故障排查。

## EmuRPM 可以做什么

- 自动识别受支持的模拟器进程，并选择相应适配器。
- 结合模拟器专属运行时结构、API、模块元数据及内存区域拓扑定位内存。
- 将模拟器 Host 内存区域映射到游戏机原生 Guest 虚拟地址。
- 通过映射层处理 Cheat Engine 的内存读取、写入和查询操作。
- 为额外内存区域或没有内置适配器的进程建立自定义 Guest/Host 映射。
- 提供地址符号、部分平台专用扫描设置，以及可选更新器和语言包机制。

## 当前支持的适配器

| 模拟器 | 平台 |
|---|---|
| Eden | Nintendo Switch |
| Ryubing | Nintendo Switch |
| Azahar | Nintendo 3DS |
| melonDS | Nintendo DS / DSi |
| PPSSPP | PlayStation Portable |
| Snes9x | Super Nintendo / SFC |
| Mesen | NES 及其他多种 8/16 位主机核心 |

完整说明见[已支持模拟器](Supported-Emulators)，具体内存区域请查看各模拟器独立页面。

## 建议阅读顺序

1. [快速开始](CN-Getting-Started)：安装并完成第一次映射。
2. [安装指南](CN-Installation)：安装、更新和卸载。
3. [更新器指南](CN-Updater-Guide)：更新器 2.0.0、目录迁移和重启要求。
4. [使用手册](CN-User-Guide)：了解插件菜单和主要操作流程。
5. [内存映射](CN-Memory-Mapping)：配置 Guest/Host 区域和手动方案。
6. [内存扫描与数值类型](CN-Scanning-and-Value-Types)：在 CE 中使用映射内存进行扫描。
7. [地址兼容性](CN-Address-Compatibility)：理解游戏机原生地址及金手指兼容边界。
8. [故障排查](CN-Troubleshooting)：解决常见安装和映射问题。

## 开发者中心

开发者中心汇总面向项目贡献者的技术文档，适用于希望了解代码结构、扩展模拟器适配器、添加语言包或参与代码维护的开发者。

1. [开发者指南](CN-Developer-Guide)：仓库结构、扩展入口、共享接口及开发流程。
2. [内部架构概览](CN-Architecture-Overview)：启动过程、适配器生命周期、映射流程及 Cheat Engine 集成方式。
3. [核心模块开发](CN-Core-Module-Development)：模块边界、加载顺序、共享状态与清理。
4. [适配器开发](CN-Adapter-Development)：适配器元数据、必需函数、进程匹配、内存扫描及清理流程。
5. [语言包开发](CN-Language-Pack-Development)：语言文件结构、加载规则和翻译约定。
6. [API 与全局变量](CN-API-and-Global-Variables)：适配器约定与旧脚本集成方式。
7. [贡献指南](CN-Contributing-Guide)：问题反馈、Pull Request、测试要求及贡献规范。

## 重要限制

- EmuRPM 负责映射模拟器进程内存，不负责模拟游戏机 CPU/GPU，也不执行游戏机金手指引擎。
- 金手指兼容指地址布局兼容，不代表能够自动将所有金手指命令、条件、按键激活规则、加密机制或代码处理器转换为 CE 表格语法。
- 自动识别依赖各模拟器版本的内部结构和运行行为。上游发生变化时，适配器可能需要维护更新。
- 可选内存区域因游戏和模拟器构建版本而异。使用地址前应确认对应区域已识别并启用。
- 外部写入可能绕过模拟器内部状态维护。写入成功不代表所有 GPU 渲染效果都会立即刷新。

## 项目链接

- [项目仓库](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin)
- [Releases 发布页](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases)
- [问题反馈](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/issues)
- [Pull Requests](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/pulls)
- [开源协议：GPL-3.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/LICENSE)

**文档对应基线：** Git Tag `v3.0.0`。请参阅 [v3.0.0 源码](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0)和 [Releases 发布页](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases)。
