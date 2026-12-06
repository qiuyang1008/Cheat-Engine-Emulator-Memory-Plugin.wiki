# 故障排查与常见问题

[English](Troubleshooting) | **简体中文**

本页整理不依赖特定模拟器构建版本或游戏的通用排查方法。

## Emulator Memory 菜单没有出现

1. 确认 `emurpm.lua` 直接位于 `Cheat Engine/autorun/`。
2. 确认完整的 `emurpm/` 文件夹已经复制。
3. 安装或替换文件后，重新启动 Cheat Engine。
4. 检查文件是否被多套了一层目录。

参见 [安装指南](CN-Installation)。

## 适配器没有显示为 Ready

1. 确认 CE 附加的是模拟器进程，而不是游戏启动器或其他辅助进程。
2. 启动游戏并等待游戏内存完成初始化。
3. 打开 **Configure Memory Mapping**，执行 **Auto Address**。
4. 在 **About & Updates** 中启用 **Enable Debug Log**，检查诊断输出。
5. 查看对应模拟器页面，了解其识别依据。

仅凭进程名称匹配，并不代表适配器一定能够通过预期运行时结构的校验。

## 预期区域没有出现

- 部分区域属于可选区域，取决于具体游戏。
- 确认当前游戏和模拟器构建版本确实提供对应内存布局。
- 查看适配器页面，并在 **Configure Memory Mapping** 中检查当前识别结果。
- 不要直接猜测缺失区域的 Host 基址并套用。

## 地址或扫描结果不正确

- 确认需要使用的是 Guest 地址，而不是 Host 地址。
- 确认相关区域已经启用。
- 检查数值类型、数据宽度和字节序。
- 确认适配器采用 Guest 原生符号，还是 Host 地址符号。Mesen 有意采用不同于 Guest 原生映射的符号规则。
- 验证游戏状态，并在游戏中数值发生变化后重新扫描。

## 手动映射被拒绝或结果异常

检查以下项目：

- Host Base Address 和 Guest Virtual Start 均能正确解析。
- Region Size 有效，或确实有意留空。
- 对应配置行已启用。
- Guest 地址区间不存在重叠。
- 配置范围没有超出预期地址空间边界。
- 表达式和全局变量解析结果符合预期。

无效区域或重叠区域可能会被跳过，并提供诊断信息。

## 写入成功，但游戏画面没有刷新

外部内存写入可能绕过模拟器内部状态维护，包括 GPU 脏页追踪。写入成功不代表所有 GPU 渲染纹理或画面效果都会立即刷新。

部分只读页面写入处理具有条件和适用范围。EmuRPM 不保证所有受保护页面或 GPU 管理页面都能安全修改。

## 在哪里查看日志？

打开 **About & Updates** 并启用 **Enable Debug Log**。重新触发问题，并在提交 [Issue](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/issues) 时附上相关日志片段。不要上传与问题无关的个人路径或敏感信息。

## Bug 报告建议包含哪些信息？

- EmuRPM 核心版本及适配器版本（如已知）。
- 模拟器名称和准确构建版本。
- Cheat Engine 版本及进程架构（如相关）。
- 游戏名称，以及当时处于运行、加载还是关闭状态。
- 执行的操作、预期结果和实际结果。
- 相关调试日志片段。
- 映射配置窗口截图（请先移除个人信息）。

相关页面：[快速开始](CN-Getting-Started) · [内存映射](CN-Memory-Mapping) · [已支持模拟器](CN-Supported-Emulators)
