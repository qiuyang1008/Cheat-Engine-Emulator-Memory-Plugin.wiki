# 安装、更新与卸载

[English](Installation) | **简体中文**

## 下载

前往 [EmuRPM Releases 发布页](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases)下载最新可用版本的 ZIP 压缩包。

发布包包含核心脚本和 `emurpm` 资源目录。也可以在仓库页面使用 **Code → Download ZIP** 下载源码；这种方式需要将压缩包中 `autorun/` 目录的内容复制到 Cheat Engine 自己的 `autorun/` 目录。

## 安装

1. 退出 Cheat Engine。
2. 解压发布包。
3. 将 `emurpm.lua` 和完整的 `emurpm` 文件夹复制到 `Cheat Engine/autorun/`。
4. 重新启动 Cheat Engine。

预期目录结构：

```text
Cheat Engine/
└── autorun/
    ├── emurpm.lua
    └── emurpm/
        ├── updater.lua
    ├── core/
    │   ├── i18n.lua
    │   ├── hooks.lua
    │   ├── types.lua
    │   ├── mapper.lua
    │   └── ui.lua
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

不要将文件放到 `autorun/autorun/`，也不要让它们继续嵌套在 ZIP 解压出来的外层文件夹中。

## 从 v2.x 升级到 v3.0.0

首次迁移到 v3.0.0 时，请手动下载 v3.0.0 Release ZIP。退出 Cheat Engine，解压 `emurpm.lua` 和完整的 `emurpm/` 目录，覆盖 `Cheat Engine/autorun/` 下的 EmuRPM 文件，然后重新启动 Cheat Engine。v3.0.0 将核心模块放在 `emurpm/core/` 下；旧版 v2.x 目录结构不包含这些文件。请勿依赖 v2.x 更新器执行这次首次结构迁移。

## 验证安装

重新启动 Cheat Engine 后，顶部菜单栏应出现 **Emulator Memory**。该菜单提供映射操作和配置入口。

如果没有出现菜单：

- 检查目录结构是否正确。
- 确认 `emurpm.lua` 直接位于 `autorun/`。
- 确认完整复制了 `emurpm/` 文件夹。
- 修正文件后重新启动 Cheat Engine。

## 更新

EmuRPM 内置可选的 2.0.0 版增量更新器。启动时检查更新不会自动下载或覆盖文件。用户主动更新的入口位于 **About & Updates**。

更新器会在安装前检查 Lua 语法和 SHA-256，尝试创建缺失的父目录，并使用临时文件和备份文件替换；替换失败时会尝试回滚。适配器和语言包更新后可热重载；入口文件、核心模块或更新器更新则会提示重启 Cheat Engine。详见[更新器指南](CN-Updater-Guide)。

手动更新时，请先关闭 Cheat Engine，再用新版本发布包中的文件替换原文件。建议先备份现有 `emurpm/` 文件夹。

## 卸载

1. 关闭 Cheat Engine。
2. 从 `Cheat Engine/autorun/` 删除 EmuRPM 自有的 `emurpm.lua`。
3. 删除 EmuRPM 自有的 `emurpm/` 目录。
4. 重新启动 Cheat Engine。

不要删除 `autorun/` 目录中的其他无关文件。

## 相关页面

[快速开始](CN-Getting-Started) · [使用手册](CN-User-Guide) · [故障排查](CN-Troubleshooting)
