# 语言包开发指南

[English](Language-Pack-Development) | 简体中文

EmuRPM 语言包是由 `core/i18n.lua` 从 `autorun/emurpm/lang/` 动态发现的 Lua 模块。语言包包含供语言选择使用的元数据，以及存放界面文本的 `strings` 表。

## 1. 文件位置与加载规则

在以下目录新增 Lua 文件：

```text
autorun/emurpm/lang/
```

例如：

```text
autorun/emurpm/lang/ja.lua
```

当前语言模块会：

1. 枚举语言目录中的 `*.lua` 文件；
2. 加载并执行每个文件；
3. 当返回值是一个表，且 `code` 为字符串、`strings` 为表时，接受该语言包；
4. 将 `code` 转为小写，并为缺少的 `name`、`version` 设置默认值；
5. 将英文排在语言菜单首位，其余语言代码按字母顺序排列。

没有返回预期结构的文件不会被注册为语言包。

## 2. 语言包结构

当前英文语言包使用以下结构：

```lua
return {
    code        = "en",
    name        = "English",
    version     = "1.0.0",
    winLangIds  = { 0x09 },
    ceFolderPat = { "en_", "en-", "english" },
    strings     = {
        menu_root = "Emulator Memory",
        -- 保留英文基线中的其他 UI 键。
    }
}
```

| 字段 | 是否必需 | 用途 |
|---|---:|---|
| `code` | 是 | 唯一语言代码；核心会将其转为小写 |
| `name` | 建议 | 语言菜单中显示的语言名称 |
| `version` | 建议 | 语言包版本；默认 `1.0.0` |
| `winLangIds` | 否 | 自动识别时使用的 Windows 主语言 ID |
| `ceFolderPat` | 否 | 与 Cheat Engine 翻译目录路径进行不区分大小写的子串匹配 |
| `strings` | 是 | 存放翻译键和值的表 |

建议使用稳定且没有歧义的语言代码，例如 `ja`、`fr`、`zh_tw`。文件名与 `code` 保持一致，便于维护。

## 3. 翻译回退机制

当前界面翻译函数 `emurpm.T(key, ...)` 按以下顺序查找文本：

1. 当前激活的语言包；
2. 英文语言包；
3. 核心内置英文回退表；
4. 如果仍未找到，则显示键名本身。

适配器可以使用 `emurpm.TF(key, fallbackEn, ...)`。它依次检查当前语言包、英文语言包、调用时提供的英文回退文本，最后回退到键名。

因此，缺少个别键通常不会导致语言包无法加载。但仍强烈建议提供完整翻译：以 `en.lua` 为键名基线，使所有已发布语言包与当前界面保持一致。

## 4. 自动语言识别

用户选择 `Auto (CE / System)` 时，当前识别顺序为：

1. 将 `ceFolderPat` 与 Cheat Engine 翻译目录函数返回的路径进行匹配；
2. 如果存在简体中文语言包，则检查 CE 主菜单第一项是否包含中日韩字符，作为兼容性识别手段；
3. 查询 Windows 用户界面语言，并与各语言包的 `winLangIds` 主语言 ID 比较；
4. 都无法匹配时回退到英文。

用户也可以手动选择语言，选择结果会保存在 EmuRPM 设置中。`ceFolderPat` 不要使用过于宽泛的片段，以免匹配其他语言目录。只有在确认 Windows 语言 ID 能准确代表目标语言时，才应加入 `winLangIds`。

## 5. 翻译质量要求

新增或更新语言包时：

- 除非界面确实删除了某个键，否则应保留英文基线中的全部键名。
- 只翻译键对应的文本，不修改键名。
- 完整保留格式占位符，例如 `%s`、`%d`，并保持其顺序。
- 保留技术标识符、文件名、API 名称、Lua 表达式和产品名称。
- 根据目标语言调整标点及换行。
- 不要增加源字符串中没有的格式化指令。
- 使用 UTF-8 编码，并确保 Lua 文件能在 Cheat Engine 的 Lua 环境中解析。
- 菜单、状态标签、警告和日志中的术语应保持一致。

缺少翻译键时核心会回退到英文，但格式占位符不一致仍可能导致消息显示错误。应重点检查包含 `%` 的字符串。

## 6. 验证清单

提交语言包前：

1. 将新语言的键名列表与 `en.lua` 对比。
2. 检查所有格式占位符是否与英文基线一致。
3. 确认文件返回了包含有效 `code` 和 `strings` 的表。
4. 重启 Cheat Engine，确认 EmuRPM 语言菜单出现新语言。
5. 测试手动切换语言。
6. 使用目标 CE 翻译目录或 Windows 用户界面语言测试自动识别。
7. 检查配置窗口、主菜单、状态消息、“关于”窗口、更新器消息及适配器日志。
8. 确认缺少翻译时能正常回退到英文，不会破坏界面。

语言包可以通过 **About & Updates → Reload Plugins** 重载。该操作会重新加载语言文件并应用界面翻译，不会重载核心模块。

## 7. 更新清单

如果语言包需要通过仓库增量更新器分发，应在根目录 `manifest.txt` 中按当前四列格式增加：

```text
emurpm/lang/ja.lua|1.0.0|lang|<64 位小写十六进制 SHA-256>
```

路径相对于 Cheat Engine 的 `autorun/` 目录。示例摘要只是占位符，发布时应换成该文件实际的小写 SHA-256；manifest 版本应与语言包 `version` 字段一致。

## 8. 源码参考

- [英文基线：`en.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/lang/en.lua)
- [简体中文语言包：`zh_cn.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/lang/zh_cn.lua)
- [语言包加载与选择逻辑：`core/i18n.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/core/i18n.lua)
- [更新清单](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)

相关页面：[内部架构概览](Architecture-Overview) · [适配器开发](Adapter-Development) · [贡献指南](Contributing-Guide)
