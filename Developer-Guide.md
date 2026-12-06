# Developer Guide

English | [简体中文](CN-Developer-Guide)

This section is for developers who want to add emulator support, translate the interface, understand the core, or contribute fixes and documentation.

## Developer documentation

| Topic | What it covers |
|---|---|
| [Architecture Overview](Architecture-Overview) | Core components, startup flow, process detection, mapping lifecycle, and cleanup |
| [Adapter Development](Adapter-Development) | Adapter loading, required callbacks, region records, scan profiles, and testing |
| [Language Pack Development](Language-Pack-Development) | Lua language-pack structure, automatic detection, fallback behavior, and validation |
| [Contributing Guide](Contributing-Guide) | Issue reports, development workflow, Pull Requests, testing expectations, and license |

## Repository layout

Installed files are organized under Cheat Engine's `autorun/` directory:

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

## Extension points at a glance

- **Adapters:** Lua files in `autorun/emurpm/adapters/` are discovered by the core. The current source requires `match`, `start`, `stop`, and `scanOnce`; see [Adapter Development](Adapter-Development).
- **Language packs:** Lua files in `autorun/emurpm/lang/` are discovered when they return a table containing `code` and `strings`; see [Language Pack Development](Language-Pack-Development).
- **External mapping values:** the documented globals include `EmuBase`, `EmuAddr`, `EmuSize`, and `EmuNote`, with numbered forms for additional rows.
- **External mapping entry point:** the core contains `emurpm.applyGlobals(regionCount, opts)`. Review the current implementation before relying on calling details or return semantics.
- **Update manifest:** root `manifest.txt` uses `relative_path_under_autorun|version|category`, with categories `core`, `lang`, and `adapter`.

## Interface stability

These extension points describe the current repository implementation, not a separately versioned SDK. Confirm callback signatures and helper behavior in the exact core version you are targeting. The public source is the authoritative reference when the Wiki and code differ.

## License and attribution

EmuRPM is distributed under GPL-3.0. The README acknowledges that the core API-hooking foundation builds on and substantially reworks the original `emurpm.lua` by Dark Byte in the Cheat Engine repository.

Related: [Supported Emulators](Supported-Emulators) · [Troubleshooting](Troubleshooting) · [Repository](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin)
