# 更新器指南

[English](Updater-Guide) | **简体中文**

v3.0.0 源码基线中的更新器版本为 2.0.0，且属于可选组件。更新器使用核心配置的仓库和分支；该 Tag 中的 `BRANCH` 值是 `main`。这说明该 Tag 中的实现配置，不代表远程分支内容会保持不变。

## 检查与安装

- 可选启动检查在后台线程中执行；发现更新时只会在菜单/About 区域显示提示，不会自动下载或覆盖文件。
- 用户可通过 **About & Updates → Check for Updates** 查看文件更新。更新器会在下载和安装前征求确认。
- 更新器比较 manifest 版本和本地文件版本，并将缺少的文件作为新增文件处理。版本比较使用数字形式的 major/minor/patch 分量。

## 清单与验证

当前清单格式为：

```text
relative_path_under_autorun|version|category|sha256
```

v3.0.0 清单中的类别为 `core`、`lang` 和 `adapter`。摘要是 64 个十六进制字符的 SHA-256。更新路径仅允许 `emurpm.lua` 以及 `emurpm/` 下的 Lua 文件。

更新器先请求 GitHub Raw，失败后再尝试 jsDelivr；两者都使用配置的分支。安装前会检查响应能否解析为 Lua、文件内部版本是否早于清单版本，以及将 CRLF 换行规范为 LF 后计算的 SHA-256 是否匹配。这些检查可以发现多种文件或传输不匹配，但不能证明更新与所有运行环境都兼容。

## 新目录与文件替换

更新器 2.0.0 可以接收新增的嵌套 Lua 文件。写入前会尝试逐级创建缺失的父目录：优先调用 Windows `kernel32.CreateDirectoryW`，再以 `lfs.mkdir` 作为回退。更新器仍需要对 Cheat Engine 的 `autorun/` 目录树有写入权限；文件系统或权限错误可能导致安装失败。

通过验证的下载会先暂存为临时文件。替换已有文件前会将其重命名为 `.bak`；提交过程中发生错误时，更新器会尝试恢复旧文件并记录回滚错误。这是尽力恢复机制，无法保证抵御所有磁盘或权限故障。

## 插件重载与重启要求

| 更新文件 | 预期行为 |
|---|---|
| 适配器文件 | 更新成功后调用 **Reload Plugins**。 |
| 语言包 | 更新成功后调用 **Reload Plugins** 并重新应用翻译。 |
| `emurpm.lua` 或 `emurpm/core/` 下的文件 | 更新器提示完整重启 Cheat Engine。 |
| `emurpm/updater.lua` | 更新器将其视为核心更新并提示重启。 |

**Reload Plugins** 会重载语言包、适配器和可选更新器，不会重载核心模块或正在运行的内存钩子。

## 从 v2.x 升级

首次从 v2.x 迁移到 v3.0.0 目录结构时，请手动下载 v3.0.0 Release ZIP。退出 Cheat Engine，解压并将 `emurpm.lua` 和完整的 `emurpm/` 目录复制到 `Cheat Engine/autorun/`，覆盖旧版 EmuRPM 文件，然后重新启动 Cheat Engine。v3.0.0 将核心移至 `emurpm/core/`；v2.x 安装目录中没有该目录。请勿依赖 v2.x 更新器执行这次首次结构迁移。

完整目录结构见[安装指南](CN-Installation)；更新和权限问题见[故障排查](CN-Troubleshooting)。

## 源码参考

- [`v3.0.0` 的 `updater.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/updater.lua)
- [`v3.0.0` 的 `manifest.txt`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)
- [安装指南](CN-Installation)
