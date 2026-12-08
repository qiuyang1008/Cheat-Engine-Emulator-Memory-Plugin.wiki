# Developer Guide

**English** | [简体中文](CN-Developer-Guide)

This guide is an entry point for developers working against the v3.0.0 source baseline. It summarizes the modular layout and points to the narrower extension references.

## Repository layout

```text
autorun/
├── emurpm.lua                 # entry point and ordered core loader
└── emurpm/
    ├── core/                  # i18n, hooks, types, mapper, ui
    ├── adapters/              # built-in emulator adapters
    ├── lang/                  # English and Simplified Chinese packs
    └── updater.lua            # optional updater
manifest.txt                   # updater file versions, categories, SHA-256 values
```

See [Architecture Overview](Architecture-Overview) for the startup sequence and [Core Module Development](Core-Module-Development) for responsibilities and lifecycle boundaries.

## Initialization and lifecycle

The entry point loads the core modules in this order: `i18n.lua`, `hooks.lua`, `types.lua`, `mapper.lua`, then `ui.lua`. After all five load, it loads language packs, resolves the active language, builds the mapping form, reads preferences, recovers a pending `All` scan-settings backup if present, discovers adapters, loads the optional updater, builds the menu, applies translations, and handles the attached process.

Adapter files are discovered from `autorun/emurpm/adapters/`; language packs are discovered from `autorun/emurpm/lang/`. A returned adapter table is validated and registered by the loader. An adapter does not need to call `emurpm.registerAdapter()` itself.

The custom value-type registration and Fast Scan guard belong to `core/types.lua`. The low-level memory hooks belong to `core/hooks.lua`. Do not transfer hook ownership to an adapter or treat the core hook module as a reloadable plug-in.

## Extension points and compatibility

| Extension | Current convention | Reference |
|---|---|---|
| Emulator adapter | Return an adapter table with a unique `id` and the required callbacks. Submit regions and scan options using the current mapper helper. | [Adapter Development](Adapter-Development) |
| Language pack | Return a table with a language `code` and `strings`; other metadata is optional/defaulted where supported. | [Language Pack Development](Language-Pack-Development) |
| Legacy scripts | Existing `EmuBase*`, `EmuAddr*`, type, and scan globals are consumed through the compatibility path. | [API and Global Variables](API-and-Global-Variables) |

These are source-level integration conventions, not a separately versioned SDK. Core functions, UI control fields, `emurpm._ctx`, and runtime state can change. Check the v3.0.0 source before depending on a name or signature.

## Diagnostics and contribution workflow

Use **About & Updates → Enable Debug Log** when reproducing an adapter or mapping issue. Record the exact emulator build, Cheat Engine version and bitness, game state, mapping rows, and relevant log excerpt. Avoid sharing unrelated personal paths.

For changes, first read the relevant module and a similar built-in implementation. Keep version values and `manifest.txt` entries consistent when release files change; the manifest records each distributed Lua file's version, category, and SHA-256. Follow the existing repository contribution and license requirements in [Contributing Guide](Contributing-Guide).

Changing an adapter or language pack can use **Reload Plugins** where applicable. Changes to `emurpm.lua`, `emurpm/core/*.lua`, or the updater require a full Cheat Engine restart. Documentation edits should update the English and Chinese counterparts together.

## Further reading

- [Architecture Overview](Architecture-Overview)
- [Core Module Development](Core-Module-Development)
- [Adapter Development](Adapter-Development)
- [Language Pack Development](Language-Pack-Development)
- [API and Global Variables](API-and-Global-Variables)
- [Updater Guide](Updater-Guide)
- [Contributing Guide](Contributing-Guide)

**Source baseline:** [Git tag `v3.0.0`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0).
