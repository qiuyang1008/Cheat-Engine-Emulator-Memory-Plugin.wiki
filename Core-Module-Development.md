# Core Module Development

**English** | [简体中文](CN-Core-Module-Development)

This page describes where v3.0.0 core behavior belongs and how the existing loader and shared state work. It documents the source layout, not a public module SDK.

## Module map

| Module | Put this kind of work here |
|---|---|
| `i18n.lua` | Language discovery and selection, translations, logging. |
| `hooks.lua` | Native-memory helpers and low-level CE memory API hooks. |
| `types.lua` | Custom value-type registration, Fast Scan behavior, and `All` scan preference management/recovery. |
| `mapper.lua` | Address-expression parsing, mapping validation, region conflict resolution, pointer mode, adapter synchronization, and mapping state. |
| `ui.lua` | Forms, menus, saved profiles, process/adapter lifecycle UI, and extension reload actions. |

The entry point `emurpm.lua` creates shared state and paths, provides a small internal context, loads these modules in the order above, and then invokes initialization. The modules do not load independently, and their order must not be changed without checking their cross-module calls.

## Shared namespace and internal context

Core functions are attached to the shared `emurpm` table. The entry point also creates `emurpm._ctx` for internal values shared during loading, including the main form reference, the helper that lists Lua files, timer cleanup, and a CE menu constant. `_ctx` is private implementation state; it is not a stable extension contract.

The current modules communicate through functions and state on `emurpm`. There is no separate dependency-injection framework or public module registry. Avoid adding a circular dependency: place behavior with its owner, expose only the narrow function needed on `emurpm`, and rely on the established load order.

## Choosing a boundary

- Put emulator-specific detection in an adapter, not in a core hook.
- Put Guest/Host region validation and pointer-mode decisions in the mapper.
- Keep `hooks.lua` responsible for the lifecycle of native API pointers and generated hook code.
- Keep CE forms and profile persistence in `ui.lua`; do not make low-level hook code depend on a particular widget.
- Keep language lookup and fallback behavior in `i18n.lua`; modules should use the translation helpers instead of duplicating language selection.
- Keep custom value-type definitions and their registration/unregistration lifecycle in `types.lua`.

## Timers, hooks, and cleanup

Core changes that introduce timers must stop and destroy them during the applicable cleanup path. Preserve the existing hook ownership: plugin reload intentionally reloads language packs, adapters, and the updater, but not the core hook module. A core module or entry-point change takes effect after a Cheat Engine restart.

Changes to mapping state should account for adapter stop, game close, process change, native-mode restore, and plugin shutdown/reinitialization. Prefer the existing lifecycle functions over adding a second owner for the same state.

## Review checklist

Before proposing a core change, inspect the corresponding v3.0.0 module and callers. Check both adapter-driven and manual mapping paths, language fallback, saved preferences, and cleanup after game/process transitions where relevant. Review English and Chinese user-facing strings together. Do not treat successful syntax loading as proof of correct runtime or concurrency behavior.

## Source references

- [Core directory at `v3.0.0`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0/autorun/emurpm/core)
- [Entry loader](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm.lua)
- [Architecture Overview](Architecture-Overview)
- [Contributing Guide](Contributing-Guide)
