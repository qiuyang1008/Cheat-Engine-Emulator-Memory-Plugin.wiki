# Architecture Overview

**English** | [简体中文](CN-Architecture-Overview)

This page describes the implementation at the Git tag [`v3.0.0`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0). The core is a set of ordered Lua modules; `autorun/emurpm.lua` is the entry point and loader.

## Project layout

```text
Cheat Engine/autorun/
├── emurpm.lua
└── emurpm/
    ├── updater.lua                 # optional updater (v2.0.0)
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

## Module responsibilities

| Component | Responsibility in v3.0.0 |
|---|---|
| `emurpm.lua` | Creates shared runtime state and paths, prepares the internal module context, loads the five core modules in order, then starts the suite. |
| `core/i18n.lua` | Discovers language packs, chooses a language, provides `T` / `TF` translation helpers, and logging. |
| `core/hooks.lua` | Owns the native-memory helpers and Cheat Engine hooks for `ReadProcessMemory`, `WriteProcessMemory`, and `VirtualQueryEx`, including Guest-to-Host region routing and thread-scoped native bypass. |
| `core/types.lua` | Registers and unloads the six optional custom value types; manages the Fast Scan guard and reversible `All` scan extension with startup recovery state. |
| `core/mapper.lua` | Parses mapping fields, validates and arbitrates Guest regions, resolves pointer mode, synchronizes adapters, and applies or restores mappings. |
| `core/ui.lua` | Builds the mapping and About forms, menus, saved profiles, adapter and process lifecycle handlers, and plugin reload controls. |
| `adapters/*.lua` | Detects emulator-specific runtime state, discovers Guest/Host regions, and supplies scan-profile defaults. |
| `lang/*.lua` | English and Simplified Chinese translation packs. |
| `updater.lua` | Optional update checks, downloads, file validation, installation and restart/reload handling. |

## Loading and initialization

The entry point loads the modules in a defined order. The modules share the `emurpm` namespace and the internal `emurpm._ctx` table prepared by the entry point. Their order is part of the current implementation; do not reorder modules based on the directory tree alone.

```mermaid
flowchart TD
    A[autorun/emurpm.lua] --> B[core/i18n.lua]
    B --> C[core/hooks.lua]
    C --> D[core/types.lua]
    D --> E[core/mapper.lua]
    E --> F[core/ui.lua]
    F --> G[Load language packs and resolve language]
    G --> H[Build mapping UI and load preferences]
    H --> I[Recover saved All-scan settings if needed]
    I --> J[Discover and load adapters]
    J --> K[Load optional updater]
    K --> L[Build menu and apply translations]
    L --> M[Handle current process state]
    M --> N[Optional startup update check]
```

Language files are discovered from `emurpm/lang/`; adapter files are discovered from `emurpm/adapters/`. The loader validates returned language and adapter tables and reports load errors in its diagnostics.

## Adapter discovery and mapping flow

The core first calls each adapter's `match(procKey, is64, nil)`. If no adapter matches, it enumerates process modules and retries with a lower-case module-name set. Registered adapters are ordered by `priority` and name. A matching process name is not sufficient evidence that a game's memory layout is ready.

An adapter discovers and validates Host ranges, then submits region records and scan-profile options through `emurpm.syncAdapterRegions(...)`. The mapper checks the records, resolves overlaps and Guest address limits, and applies the accepted rows. The default form has 12 rows and can be expanded up to 128; that capacity does not guarantee that all submitted rows will pass validation or be mapped.

The mapper distinguishes Guest virtual addresses, used by the mapped CE view, from Host process addresses, which point into emulator memory. Adapter-specific optional regions can vary by game and emulator build.

## Cheat Engine hooks and limitations

`hooks.lua` owns the low-level API hooks. Adapter code should not install or replace these hooks itself. The hooks route relevant reads, writes, and queries through the active region table. A 64-bit read-only-page write path is conditional and reports protection-restoration failures; it is not a guarantee that protected pages can be safely changed. External writes can also bypass emulator bookkeeping such as GPU dirty-page tracking, so a successful memory write may not refresh the game's rendered state.

`withNativeMemory(callback)` temporarily requests native CE memory behavior for work that needs the unvirtualized process view. The helper is restricted to the CE main thread and is not a general synchronization primitive. This does not establish that all plugin callbacks or custom types are thread-safe.

## Reload and restart behavior

The About window's **Reload Plugins** action reloads language packs, adapters, and the optional updater, then refreshes translations and process state. It does not reload the core modules or the active low-level hooks. Use a full Cheat Engine restart after changing `emurpm.lua` or anything under `emurpm/core/`.

The updater follows the same distinction: adapter and language-pack changes can be hot-reloaded when applicable; an update to the entry point, a core module, or the updater requests a Cheat Engine restart. See [Updater Guide](Updater-Guide).

## Extension boundary

Adapter tables and the region-sync convention are the current integration surface used by the built-in adapters. They are not a separately versioned SDK. `emurpm._ctx`, most core functions, UI fields, and runtime state are implementation details. Check the exact target tag before depending on them; see [Adapter Development](Adapter-Development), [Core Module Development](Core-Module-Development), and [API and Global Variables](API-and-Global-Variables).

## Source references

- [`autorun/emurpm.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm.lua)
- [Core modules](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0/autorun/emurpm/core)
- [Adapters](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0/autorun/emurpm/adapters)
- [`updater.lua` and `manifest.txt`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)

Related: [Developer Guide](Developer-Guide) · [Adapter Development](Adapter-Development) · [Language Pack Development](Language-Pack-Development)
