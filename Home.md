# EmuRPM Wiki

**English** | [简体中文](CN-Home)

Welcome to the documentation for **EmuRPM**, a Cheat Engine (CE) `autorun` plugin suite for emulator memory discovery and Guest/Host address mapping.

EmuRPM detects supported emulator processes, resolves game-memory regions using emulator-specific runtime evidence, and exposes selected regions through console-native Guest address layouts in Cheat Engine.

> This Wiki is a practical companion to the [repository README](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin#readme). The README introduces the project; this Wiki explains installation, operation, mapping behavior, emulator-specific regions, and troubleshooting.

## What EmuRPM does

- Detects supported emulator processes and selects the corresponding adapter.
- Resolves memory regions using emulator-specific runtime structures, APIs, metadata, and region topology.
- Maps selected emulator Host ranges to console-native Guest virtual addresses.
- Routes Cheat Engine memory read, write, and query operations through the mapping layer.
- Supports custom Guest/Host mappings for additional regions or processes without a built-in adapter.
- Provides address symbols, selected platform-specific scan settings, and optional updater/language-pack support.

## Supported adapters

| Emulator | Platform |
|---|---|
| Eden | Nintendo Switch |
| Ryubing | Nintendo Switch |
| Azahar | Nintendo 3DS |
| melonDS | Nintendo DS / DSi |
| PPSSPP | PlayStation Portable |
| Snes9x | Super Nintendo / SFC |
| Mesen | NES and multiple other 8-/16-bit console cores |

See [Supported Emulators](Supported-Emulators) for the overview and individual adapter pages for region details.

## Start here

1. [Getting Started](Getting-Started) — install and perform the first mapping.
2. [Installation](Installation) — installation, update, and removal details.
3. [Updater Guide](Updater-Guide) — updater 2.0.0 behavior, migration, and restart requirements.
4. [User Guide](User-Guide) — understand the plugin menu and main workflow.
5. [Memory Mapping](Memory-Mapping) — configure Guest/Host regions and custom profiles.
6. [Scanning and Value Types](Scanning-and-Value-Types) — use mapped memory with Cheat Engine scans.
7. [Address Compatibility](Address-Compatibility) — understand console-native address layouts and cheat-code limitations.
8. [Troubleshooting](Troubleshooting) — diagnose common setup and mapping issues.

## Developer Center

The Developer Center collects the technical documentation for contributors who want to understand the codebase, extend an adapter, add a language pack, or submit changes.

1. [Developer Guide](Developer-Guide) — repository structure, extension points, shared interfaces, and development workflow.
2. [Architecture Overview](Architecture-Overview) — startup sequence, adapter lifecycle, mapping flow, and Cheat Engine integration.
3. [Core Module Development](Core-Module-Development) — module boundaries, load order, shared state, and cleanup.
4. [Adapter Development](Adapter-Development) — adapter metadata, required functions, matching logic, scanning, and cleanup.
5. [Language Pack Development](Language-Pack-Development) — language file structure, loading rules, and translation conventions.
6. [API and Global Variables](API-and-Global-Variables) — current adapter conventions and legacy script integration.
7. [Contributing Guide](Contributing-Guide) — issue reports, pull requests, testing expectations, and contribution requirements.

## Important limitations

- EmuRPM maps emulator-process memory; it does not emulate a console CPU/GPU or execute a console cheat engine.
- Cheat-code compatibility means compatible address layouts. It does not automatically translate every cheat command, condition, activation rule, encryption scheme, or code handler into Cheat Engine table syntax.
- Automatic detection depends on the internal structures and behavior of each emulator build. Upstream changes may require adapter maintenance.
- Optional regions vary by game and emulator build. Verify that a region is detected and enabled before using its address.
- External writes can bypass emulator-side bookkeeping. A successful write does not guarantee that every GPU-rendered visual effect refreshes immediately.

## Links

- [Repository](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin)
- [Releases](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases)
- [Issue tracker](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/issues)
- [Pull Requests](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/pulls)
- [License: GPL-3.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/main/LICENSE)

**Documentation baseline:** Git tag `v3.0.0`. See the [v3.0.0 source](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0) and [Releases page](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases).
