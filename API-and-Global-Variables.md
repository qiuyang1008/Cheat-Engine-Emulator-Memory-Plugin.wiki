# API and Global Variables

**English** | [简体中文](CN-API-and-Global-Variables)

This is a source-level reference for the v3.0.0 adapter conventions and legacy global-variable bridge. EmuRPM does not publish a separately versioned or compatibility-guaranteed SDK; check the target source before relying on these names or signatures.

## Adapter integration conventions

Built-in adapters return a table with a unique `id` and the required `match`, `start`, `stop`, and `scanOnce` callbacks. The loader validates and registers the returned table. It is not necessary for an adapter file to call `emurpm.registerAdapter()` directly.

The main region-sync helper used by built-in adapters is:

```lua
emurpm.syncAdapterRegions(adapter, regionList, scanOpts, previewOnly)
```

Each accepted region record can contain:

| Field | Meaning |
|---|---|
| `base` | Host base address in the emulator process; must pass `emurpm.isValidPtr`. |
| `addr` | Guest virtual start address; defaults to `0`. |
| `size` | Region size in bytes; an omitted size is passed to the mapper's unlimited-range handling. A supplied size must be positive. |
| `note` | Display note; optional. `noteKey`, `noteFallback`, and `noteArgs` support translated adapter notes. |
| `enable` | Initial row state; defaults to enabled unless explicitly `false`. |

The helper accepts up to the core's 128-region hard limit. `previewOnly = true` fills the mapping form for review; `false` applies the adapter regions. Its current return value is the number of accepted records.

Current scan-profile keys are `type3B`, `be2`, `be3`, `be4`, `floatBE`, `doubleBE`, `noFastScan`, and `ptrMode`. The first six enable their corresponding custom value types. `noFastScan` requests the Fast Scan guard. `ptrMode` uses `0` through `3`; user selection can override the adapter's mode. See [Adapter Development](Adapter-Development) for the callback contract.

Other helpers used in adapter integration include `emurpm.withNativeMemory(callback)`, `emurpm.isValidPtr(address, is64)`, `emurpm.regSym(name, address)`, `emurpm.onAdapterGameClosed(adapter)`, and the localization helpers `emurpm.T(...)` / `emurpm.TF(...)`. `withNativeMemory` is restricted to the CE main thread. These helpers are current conventions, not stable ABI/API promises.

`emurpm.applyGlobals(regionCount, opts)` is a compatibility entry point for existing scripts that populate the globals below. It transfers them to the mapping form and applies the mapping; it is not required for normal adapter development. Call it on the CE thread because it updates UI and mapping state.

## Legacy region globals

`N` is a one-based slot number. The current UI starts with 12 rows and can grow to 128.

| Global | Meaning |
|---|---|
| `EmuBase1..N` | Host base addresses in the emulator process. |
| `EmuAddr1..N` | Guest virtual start addresses. |
| `EmuSize1..N` | Region sizes. |
| `EmuNote1..N` | Region labels shown in the mapping form. |
| `EmuEnable1..N` | Optional boolean enable flag; when absent, populated base rows default to enabled. |

Do not interchange `EmuBaseN` (Host) with `EmuAddrN` (Guest). The globals are an existing compatibility bridge; new adapters should submit structured region records through `syncAdapterRegions`.

## Legacy scan and pointer globals

The following booleans seed the corresponding mapping-form options when present:

| Global | Option |
|---|---|
| `EmuType3B` | `3 Bytes` |
| `EmuTypeBE2` | `2 Byte Big Endian` |
| `EmuTypeBE3` | `3 Byte Big Endian` |
| `EmuTypeBE4` | `4 Byte Big Endian` |
| `EmuTypeFBE` | `Float Big Endian` |
| `EmuTypeDBE` | `Double Big Endian` |
| `EmuNoFastScan` | `Disable Fast Scan` |

`EmuPtrMode` can provide the adapter's pointer-mode value: `0` = Off, `1` = 32-bit LE, `2` = 32-bit MIPS LE (Mirror), and `3` = 32-bit Big Endian. The user's explicit selector takes precedence when not set to Auto. The 32-bit modes apply to relevant Guest address layouts; they do not change the 64-bit Host process pointer width.

## Address and memory behavior

Guest virtual addresses identify console-side offsets. Host addresses identify ranges in the emulator process. Adapters determine their relationship; a familiar Guest address does not by itself validate a Host mapping.

The hooks route Cheat Engine `ReadProcessMemory`, `WriteProcessMemory`, and `VirtualQueryEx` operations through the active region table. Region boundaries and current process memory properties still apply. The conditional 64-bit read-only-page write path can report protection restoration errors, and direct writes may bypass emulator/GPU state tracking. Do not treat a successful CE write as proof that a protected page or rendered game state was safely updated.

## Related references

- [Architecture Overview](Architecture-Overview)
- [Adapter Development](Adapter-Development)
- [Memory Mapping](Memory-Mapping)
- [Scanning and Value Types](Scanning-and-Value-Types)
- [Source tag `v3.0.0`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/tree/v3.0.0)
