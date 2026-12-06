# Developer Guide

**English** | [简体中文](CN-Developer-Guide)

This page describes the extension points documented by the repository. It intentionally does not invent undocumented adapter callbacks or internal function signatures.

## Repository layout

The installed files are organized under Cheat Engine's `autorun/` directory:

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

## Adapter extension point

The core dynamically discovers Lua adapter files placed under:

```text
autorun/emurpm/adapters/
```

The repository README states that a new adapter can be added as a Lua file in this directory and discovered by the core without normally modifying the core file.

Before implementing an adapter:

1. Review the current core script and at least one existing adapter.
2. Confirm the adapter registration and callback contract from the actual source code.
3. Identify the target emulator's memory model and the runtime evidence used to locate its regions.
4. Validate candidate regions before publishing them as Guest/Host mappings.
5. Handle process/game changes and stale symbols consistently with the existing adapters.
6. Test against the exact emulator build(s) you intend to support.

**Important:** The public README describes the extension point but does not specify a stable, versioned adapter API. Do not copy assumed function names or callback signatures from this overview; use the current source as the contract.

## External Lua mapping values

The project documents the following global-variable naming convention:

- `EmuBase` — Host base address value.
- `EmuAddr` — Guest virtual start value.
- `EmuSize` — region size value.
- `EmuNote` — region note/description value.

Numbered forms such as `EmuBase1`, `EmuAddr1`, `EmuSize1`, and `EmuNote1` can be used for multiple rows. The `Preset Vars` button can populate the corresponding names in empty fields.

The project also documents an `applyGlobals()` entry point for submitting mapping information from existing Lua scripts or third-party adapters. Review the current implementation before relying on argument details or return semantics.

## Language packs

Language files are dynamically discovered under:

```text
autorun/emurpm/lang/
```

The repository currently includes `en.lua` and `zh_cn.lua`. Language selection can follow the Cheat Engine interface language or Windows UI language, can be manually selected, and falls back to English when a language is not recognized.

Use an existing language file as the formatting and key reference. Keep translations aligned with the actual UI strings.

## Update manifest

The repository root contains `manifest.txt`. Its documented format is:

```text
relative_path_under_autorun|version|category
```

Categories are `core`, `lang`, and `adapter`. Check the current updater implementation and manifest before adding a distributable file.

## Testing and contribution

- Test the adapter against a clearly identified emulator build.
- Confirm region detection, Guest/Host translation, and game close/reload behavior.
- Check that invalid or overlapping mappings are rejected safely.
- Keep debug output useful and avoid unnecessary logging in normal operation.
- Open an [Issue](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/issues) for bugs or adapter requests.
- Submit changes through a pull request when contributing to the repository.

## License and acknowledgement

The project is distributed under GPL-3.0. The README acknowledges that the core API-hooking foundation builds on and substantially reworks the original `emurpm.lua` by Dark Byte in the [Cheat Engine repository](https://github.com/cheat-engine/cheat-engine/blob/master/Cheat%20Engine/bin/autorun/emurpm.lua).

Related: [Supported Emulators](Supported-Emulators) · [Troubleshooting](Troubleshooting)
