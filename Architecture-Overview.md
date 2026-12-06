# Architecture Overview

English | [简体中文](CN-Architecture-Overview)

This page describes the current EmuRPM implementation architecture. It is based on the repository's `main` branch and core version **2.1.0**. The architecture and extension points may change in later releases.

## 1. Repository layout

```text
autorun/
├── emurpm.lua                 # Core engine, UI, memory mapping, lifecycle
└── emurpm/
    ├── updater.lua            # Optional updater module
    ├── lang/
    │   ├── en.lua             # English language pack and fallback baseline
    │   └── zh_cn.lua          # Simplified Chinese language pack
    └── adapters/
        ├── azahar.lua
        ├── eden.lua
        ├── melonds.lua
        ├── mesen.lua
        ├── ppsspp.lua
        ├── ryubing.lua
        └── snes9x.lua

manifest.txt                   # Incremental updater manifest
```

The files are separated by responsibility:

| Component | Responsibility |
|---|---|
| `emurpm.lua` | Initializes the suite, builds the UI, loads extensions, detects the attached process, coordinates adapters, and installs/restores the memory mapping layer |
| `adapters/*.lua` | Emulator-specific process matching, memory discovery, region validation, symbols, and game lifecycle handling |
| `lang/*.lua` | UI translations and language metadata |
| `updater.lua` | Optional update functionality; loaded only when the file is present |
| `manifest.txt` | Lists distributable files, their component versions, and categories |

## 2. Startup sequence

At startup, the core performs the following high-level sequence:

1. Resolves the Cheat Engine `autorun` directory and EmuRPM subdirectories.
2. Loads language packs from `emurpm/lang/*.lua`.
3. Loads saved preferences and builds the mapping configuration form.
4. Loads adapter modules from `emurpm/adapters/*.lua`.
5. Attempts to load the optional updater.
6. Builds the main menu, applies translations, and checks the currently attached process.

Lua files are discovered from their directories and loaded as modules. A language file must return a valid language table. An adapter file must return an adapter table that passes the core's registration checks.

## 3. Adapter discovery and process matching

The core loads adapter files and registers returned tables. The current registration contract requires these functions:

- `match(procKey, is64, modSet)`
- `start()`
- `stop()`
- `scanOnce(previewOnly)`

The optional metadata fields are `name`, `version`, and `priority`. Missing values receive defaults in the core. Adapters are sorted by ascending `priority`, then by name.

Process matching uses two passes:

1. The core first calls each adapter's `match` function with the process key and target bitness, without a module set.
2. If no adapter matches, the core enumerates modules and calls `match` again with a lower-case module-name set.

The second pass helps adapters recognize executables whose names differ from the usual process name, or emulators whose relevant implementation is exposed through a module. An adapter should avoid broad matching that could claim unrelated processes.

## 4. Memory discovery and mapping flow

A typical adapter performs these operations:

1. Identify the emulator process and determine whether a game is loaded.
2. Read emulator-specific runtime structures or query supported APIs.
3. Validate candidate Host addresses, sizes, and region relationships.
4. Convert the discovered regions into a list of Guest/Host mapping records.
5. Submit the records through `emurpm.syncAdapterRegions(...)`.

The current region record fields are:

| Field | Meaning | Default / validation |
|---|---|---|
| `base` | Host base address | Required; must pass `emurpm.isValidPtr` |
| `addr` | Guest virtual start address | Defaults to `0` |
| `size` | Region size in bytes | `nil` means the mapper's unlimited-range handling; a supplied size must be a positive number |
| `note` | Region description | Defaults to an empty string |
| `enable` | Whether the region is enabled | Defaults to `true`; only explicit `false` disables it |

The current `syncAdapterRegions` implementation caps accepted regions at `HARD_MAX_REGIONS` (128). Invalid Host bases and invalid supplied sizes are skipped. The helper also transfers the adapter's scan profile into the core.

When `previewOnly` is true, the core fills the configuration form for review without activating the mapping. When it is false, the core applies the region configuration and associates it with the adapter.

## 5. Cheat Engine integration

After a valid mapping is applied, the core installs its memory mapping layer so Cheat Engine can use Guest addresses while the adapter supplies the corresponding Host regions. The mapping layer handles the relevant memory read, write, and query operations.

The core also manages restoration of native Cheat Engine memory behavior. This is important when:

- the user restores native memory mode;
- the attached process changes or closes;
- an adapter is stopped or replaced;
- the plugin is reloaded.

Adapter code should not independently replace or manipulate the core's API hooks. Use the documented mapping helpers and let the core own hook lifecycle.

## 6. Runtime states

The current core uses the following `runMode` values:

| State | Meaning |
|---|---|
| `idle` | No active mapping workflow |
| `adapter_wait` | A matched adapter is active and waiting for a game or usable game-memory layout |
| `adapter_active` | Adapter-discovered regions are actively mapped |
| `adapter_manual` | The user has manually changed an adapter-provided configuration; adapter synchronization is paused |
| `manual_active` | A manually configured mapping is active without adapter-driven discovery |

These are implementation state names, not a public state-machine API. They are useful when reading logs and the core source.

## 7. Game close and process-change cleanup

Adapters should clear their own cached addresses and registered symbols when the game closes. They can then call:

```lua
emurpm.onAdapterGameClosed(adapter)
```

The core clears EmuRPM mapping globals and the configuration form, restores native memory mode while keeping the adapter in its waiting state, and updates the status UI.

When the attached process changes, the core performs broader cleanup: it removes the mapping hook, restores native behavior, stops the active adapter, clears mapping globals, and then detects the new process. Adapter implementations should not assume that a Host address remains valid after a game or process transition.

## 8. Shared helpers and extension boundaries

The current core exposes helper functions used by the built-in adapters, including:

- `emurpm.isValidPtr(addr, is64)`
- `emurpm.alignUp(value, alignment)`
- `emurpm.readSignedInt32(address)`
- `emurpm.readU32FromBytes(bytes, index)`
- `emurpm.readU64FromBytes(bytes, index)`
- `emurpm.regSym(name, address)`
- `emurpm.withNativeMemory(callback)`
- `emurpm.syncAdapterRegions(adapter, regions, scanOpts, previewOnly)`
- `emurpm.onAdapterGameClosed(adapter)`
- `emurpm.T(key, ...)` and `emurpm.TF(key, fallbackEn, ...)`

These names and signatures reflect the current source. They are not a separately versioned or compatibility-guaranteed SDK. Before using one, inspect its implementation in the core version you are targeting.

## 9. Source references

- [Core engine: `autorun/emurpm.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/autorun/emurpm.lua)
- [Adapter example: Eden](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/autorun/emurpm/adapters/eden.lua)
- [English language pack](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/autorun/emurpm/lang/en.lua)
- [Update manifest](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/manifest.txt)

Related: [Developer Guide](Developer-Guide) · [Adapter Development](Adapter-Development) · [Language Pack Development](Language-Pack-Development) · [Contributing Guide](Contributing-Guide)
