# 开发者指南

[English](Developer-Guide) | **简体中文**

本页介绍仓库已公开说明的扩展入口。对于 README 未公开的适配器回调和内部函数签名，本页不会凭空编造。

## 仓库目录结构

安装文件位于 Cheat Engine 的 `autorun/` 目录下：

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

## 适配器扩展入口

核心程序会动态发现放置在以下目录中的 Lua 适配器文件：

```text
autorun/emurpm/adapters/
```

项目 README 说明，通常只需将新的 Lua 适配器放入该目录，核心程序即可自动发现，无需修改核心文件。

开发适配器前建议：

1. 阅读当前核心脚本和至少一个现有适配器。
2. 从实际源码确认适配器注册方式、回调约定及生命周期。
3. 分析目标模拟器的内存模型，以及可用于定位内存区域的运行时证据。
4. 对候选区域进行校验后，再发布为 Guest/Host 映射。
5. 按现有适配器的方式处理进程/游戏切换及过期符号。
6. 使用计划支持的准确模拟器构建版本进行测试。

**重要说明：** 当前公开 README 介绍了适配器扩展入口，但没有定义稳定且带版本号的适配器 API。不要根据本概览自行假设函数名或回调签名，应以当前源码为准。

## 外部 Lua 映射变量

项目公开的全局变量命名约定包括：

- `EmuBase`：Host 起始地址。
- `EmuAddr`：Guest 虚拟起始地址。
- `EmuSize`：区域大小。
- `EmuNote`：区域备注或说明。

多区域可以使用 `EmuBase1`、`EmuAddr1`、`EmuSize1`、`EmuNote1` 等带编号的变量。点击 **Preset Vars** 可以为尚未填写的配置行预置对应变量名。

项目还公开了 `applyGlobals()` 映射提交入口，供已有 Lua 脚本或第三方适配器提交映射信息。使用前应查阅当前实现，不要仅凭本页推断参数细节或返回值语义。

## 语言包

语言文件通过以下目录动态发现：

```text
autorun/emurpm/lang/
```

仓库当前包含 `en.lua` 和 `zh_cn.lua`。语言选择可以跟随 Cheat Engine 界面语言或 Windows UI 语言，也可以手动指定；无法识别时回退到英文。

新增语言时，应以现有语言文件作为格式和键名参考，并确保译文与实际 UI 字符串保持一致。

## 更新清单

仓库根目录的 `manifest.txt` 使用以下格式：

```text
relative_path_under_autorun|version|category
```

类别包括 `core`、`lang` 和 `adapter`。新增发布文件前，应检查当前更新器实现和 manifest 清单。

## 测试与贡献

- 使用明确标注的模拟器构建版本测试适配器。
- 验证区域识别、Guest/Host 地址转换，以及游戏关闭和重新加载行为。
- 检查无效或重叠映射是否会被安全拒绝。
- 保持调试输出有用，避免正常运行时产生不必要日志。
- Bug 或新适配器需求可通过 [Issue](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/issues)反馈。
- 欢迎通过 Pull Request 为仓库贡献修改。

## 开源协议与致谢

项目基于 GPL-3.0 发布。README 说明，核心 API Hook 基础建立在 Cheat Engine 作者 Dark Byte 的原版 `emurpm.lua` 之上，并进行了大幅重构和扩展。原始文件位于 [Cheat Engine 仓库](https://github.com/cheat-engine/cheat-engine/blob/master/Cheat%20Engine/bin/autorun/emurpm.lua)。

相关页面：[已支持模拟器](CN-Supported-Emulators) · [故障排查](CN-Troubleshooting)
