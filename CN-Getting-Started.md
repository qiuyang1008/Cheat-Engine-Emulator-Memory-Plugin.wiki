# 快速开始

[English](Getting-Started) | **简体中文**

本页带你从安装 EmuRPM 到完成第一次模拟器内存扫描。

## 开始前准备

- 已安装 Cheat Engine。
- 已安装受支持的模拟器，并准备好可运行的游戏。
- 从 [Releases 发布页](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases)下载 EmuRPM ZIP 压缩包。
- 能够在 Cheat Engine 的进程列表中识别模拟器进程。

本 Wiki 不预设统一的 Cheat Engine 或模拟器最低版本要求。具体适配情况取决于实际模拟器构建版本及其内存结构。

## 1. 安装插件

1. 关闭 Cheat Engine。
2. 从发布包中解压 `emurpm.lua` 和 `emurpm` 文件夹。
3. 将两者复制到 `Cheat Engine/autorun/`。
4. 确认 `emurpm.lua` 直接位于 `autorun` 目录下，不要多套一层同名文件夹。
5. 重新启动 Cheat Engine。

完整目录结构及更新、卸载说明见 [安装指南](CN-Installation)。

## 2. 附加模拟器进程

1. 启动模拟器。
2. 启动游戏，并等待游戏进入内存已初始化的状态。
3. 在 Cheat Engine 中附加模拟器进程。
4. 打开顶部的 **Emulator Memory** 菜单。

## 3. 应用自动识别的映射

选择 `Apply Emu Mapping [Ready: <Emulator>]`。适配器将执行识别流程，并应用当前进程和游戏中能够通过校验的内存区域。

如果菜单没有显示可用的 Ready 适配器，请查看 [故障排查](CN-Troubleshooting)。

## 4. 检查映射区域

打开 **Configure Memory Mapping**，检查自动识别到的区域，并确认准备使用的区域处于启用状态。点击 **Auto Address** 可以重新执行识别并预览当前结果。

内存区域是否可用取决于具体游戏。不要假定每款游戏都存在所有可选区域。

## 5. 在 Cheat Engine 中扫描

使用 Cheat Engine 原有的扫描流程。EmuRPM 通过内存 API 映射层向 CE 提供已映射的 Guest 地址空间，因此通常不需要手工将每个扫描结果从 Host 基址换算回来。

平台专用数值类型和指针说明见 [内存扫描与数值类型](CN-Scanning-and-Value-Types)。

## 6. 恢复原生内存访问

如需停止使用映射层并恢复 Cheat Engine 对目标进程的普通内存访问，选择 **Emulator Memory → Restore Native Memory Mode**。

## 可选：附加进程时自动应用

打开 **Configure Memory Mapping**，启用 **Auto-apply mapping on process attach**，之后附加匹配进程时即可自动启用映射。

## 可选：启用诊断日志

排查问题时，打开 **About & Updates** 并启用 **Enable Debug Log**。插件默认保持安静，不输出大量日志。

下一步：[使用手册](CN-User-Guide) · [内存映射](CN-Memory-Mapping) · [故障排查](CN-Troubleshooting)
