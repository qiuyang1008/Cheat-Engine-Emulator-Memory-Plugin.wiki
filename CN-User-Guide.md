# 使用手册

[English](User-Guide) | **简体中文**

## 主菜单

**Emulator Memory** 是 EmuRPM 的主要操作入口。

| 操作项 | 用途 |
|---|---|
| `Apply Emu Mapping [Ready: <Emulator>]` | 启动已就绪的适配器，并应用其识别到的映射。 |
| **Apply Emu Mapping [Manual Setup]** | 为没有内置适配器的进程进入手动映射流程。 |
| **Configure Memory Mapping** | 查看和编辑映射区域及相关设置。 |
| **Restore Native Memory Mode** | 取消当前映射层，恢复 CE 原生内存访问。 |

**About & Updates** 区域提供更新相关操作和调试日志开关。

## 常见使用流程

1. 启动模拟器并载入游戏。
2. 在 Cheat Engine 中附加模拟器进程。
3. 在 **Emulator Memory** 中应用已就绪的适配器。
4. 打开 **Configure Memory Mapping** 检查识别到的区域。
5. 根据需要启用可选区域。
6. 使用 Cheat Engine 原有工具扫描或查看内存。
7. 不再需要映射时，恢复原生内存模式。

## 自动模式与手动模式

对于受支持的模拟器，**Auto Address** 会执行一次识别，并预览适配器当前发现的区域。

- 不修改配置，直接点击 **Apply**，即可恢复适配器驱动的自动模式。
- 修改一个或多个区域后点击 **Apply**，则会使用手动覆盖配置。
- 手动覆盖模式下，适配器后台定时器会暂停，避免自动识别结果覆盖用户配置。
- 再次执行 **Auto Address** 并应用，即可返回自动识别模式。

## 32-bit Pointer Mode

下拉框提供 **Auto [Active Mode]**、**Off**、**32-bit LE**、**32-bit MIPS LE (Mirror)** 和 **32-bit Big Endian**。Auto 显示当前有效模式，可采用适配器提供的模式或带保护条件的 Guest 布局启发式判断。手动选择会覆盖适配器/自动结果，并可随按进程保存的手动方案保存。映射激活时，模式修改立即生效。这些选项适用于相应的 32 位 Guest 指针布局；它们不改变 Host 进程指针宽度，也不是 64 位 Switch 指针的通用设置。

## 即时生效的扫描设置

映射激活时，六种自定义数值类型开关、**32-bit Pointer Mode**、**Disable Fast Scan** 和 **Expand 'All' Scan (1B/2B/Custom)** 的修改立即生效。编辑内存区域行仍需点击 **Apply**。

配置器默认有 12 行，容量最多扩展到 128 行。地址校验、区域冲突和可用地址空间仍决定哪些行可以应用。自定义类型精度及 `All` 搜索行为见[内存扫描与数值类型](CN-Scanning-and-Value-Types)。

## 附加进程时自动应用

**Auto-apply mapping on process attach** 允许在附加匹配进程时自动应用可用映射。对具体游戏开展扫描前，仍建议先在配置窗口确认映射区域。

## 诊断日志

插件默认不会输出大量日志。提交问题前，可在 **About & Updates** 中启用 **Enable Debug Log**，重新触发问题，并在 Issue 中附上相关日志。分享日志前，请删除与问题无关的个人路径或敏感信息。

## 相关页面

[内存映射](CN-Memory-Mapping) · [内存扫描与数值类型](CN-Scanning-and-Value-Types) · [已支持模拟器](CN-Supported-Emulators) · [故障排查](CN-Troubleshooting)
