# 内存映射

[English](Memory-Mapping) | **简体中文**

EmuRPM 将模拟器进程中的 **Host（宿主机）内存区域** 映射到游戏机侧的 **Guest（客户机）虚拟地址**。

- **Host 地址：** 模拟器进程在 Windows 进程地址空间中使用的地址。
- **Guest 地址：** 通过 EmuRPM 映射层向 Cheat Engine 暴露的游戏机原生虚拟地址。

映射后，Cheat Engine 可以使用游戏机侧地址，EmuRPM 负责将相关内存操作转换到对应的 Host 内存区域。

## 映射配置项

| 配置项 | 含义 |
|---|---|
| **Host Base Address** | 模拟器进程中内存块的起始地址。支持数值，以及 CE 可解析的符号/表达式。 |
| **Guest Virtual Start** | 希望该 Host 内存块在 CE 中对应的 Guest 虚拟起始地址。 |
| **Region Size** | 映射字节数。留空时按插件的无限范围处理规则执行，但仍受地址空间和重叠检查约束。 |
| **Region Note** | 区域说明文字，也可解析 `EmuNote` 全局变量。 |
| **Enable / Region** | 控制该配置行是否参与当前映射。 |

## 映射区域数量

配置器默认提供 12 行，最多可扩展至 128 个映射区域。对于由多个不连续区域组成的游戏机内存模型，这种方式更灵活。

## 地址输入方式

地址字段支持：

- 十六进制数值地址。
- Cheat Engine 可解析的符号或表达式。
- 插件全局变量。
- 插件支持的受限算术表达式。

配置应用前，地址必须能够解析为有效地址。配置器会显示解析结果；无效区域或 Guest 地址重叠的区域会被跳过，并提供诊断信息。

## Preset Vars

点击 **Preset Vars** 可以为尚未填写的字段预置变量名，例如：

```text
EmuBase1
EmuAddr1
EmuSize1
EmuNote1
```

后续区域使用对应的递增编号。Lua 脚本或外部适配器可以负责提供这些变量的实际值。

## Auto Address 与手动覆盖

对于内置适配器：

1. 点击 **Auto Address** 执行识别并预览当前区域。
2. 检查识别到的地址范围。
3. 不修改配置直接点击 **Apply**，恢复适配器驱动的自动模式。
4. 如需覆盖适配器结果，修改一个或多个区域后点击 **Apply**。
5. 再次点击 **Auto Address** 并应用，即可返回自动识别模式。

手动覆盖生效期间，适配器后台定时器会暂停。

## 32-bit Pointer Mode 与即时设置

指针模式下拉框提供 **Auto [Active Mode]**、**Off**、**32-bit LE**、**32-bit MIPS LE (Mirror)** 和 **32-bit Big Endian**。Auto 显示有效模式，可采用适配器提供的模式或带保护条件的 Guest 布局启发式判断。手动选择优先，可随按进程保存的手动方案保存，并在映射激活时立即生效。此设置适用于相应的 32 位 Guest 指针，不会改变 Host 进程指针宽度。

映射激活时，六种自定义数值类型开关、指针模式、**Disable Fast Scan** 和 **Expand 'All' Scan (1B/2B/Custom)** 会立即生效。修改区域行仍需点击 **Apply**。详见[内存扫描与数值类型](CN-Scanning-and-Value-Types)。

## 保存手动方案

对于没有内置适配器的进程，选择 **Apply Emu Mapping [Manual Setup]**，自行填写 Guest/Host 地址范围。手动配置按进程名保存，之后附加匹配进程时可以自动应用。

## 恢复原生内存模式

选择 **Emulator Memory → Restore Native Memory Mode**，即可取消当前映射并恢复 Cheat Engine 对目标进程的普通内存访问。

## 配置检查清单

应用映射前，请确认：

- Host Base Address 解析到预期的内存块。
- Guest Virtual Start 是正确的游戏机地址。
- Region Size 与可访问范围匹配，或确实有意留空。
- 对应配置行已启用。
- Guest 地址区间不存在重叠。
- 当前游戏和模拟器版本确实提供所需的可选区域。

下一步：[地址兼容性](CN-Address-Compatibility) · [已支持模拟器](CN-Supported-Emulators) · [故障排查](CN-Troubleshooting)
