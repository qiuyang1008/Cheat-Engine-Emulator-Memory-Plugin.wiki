# Supported Emulators

**English** | [简体中文](CN-Supported-Emulators)

The repository currently contains seven emulator adapters. The exact regions available depend on the running game, emulator build, and detected memory layout.

| Emulator | Platform | Main regions / notes |
|---|---|---|
| [Eden](Eden) | Nintendo Switch | `NsMain`, heap and alias regions; optional SubSDK modules. |
| [Ryubing](Ryubing) | Nintendo Switch | `NsMain`, heap and alias regions; optional SubSDK modules. |
| [Azahar](Azahar) | Nintendo 3DS | `CtrCode`, `CtrHeap`, `CtrLinear`; optional CRO regions. |
| [melonDS](melonDS) | Nintendo DS / DSi | Main RAM, Shared WRAM, ARM7 WRAM, DTCM, cartridge ROM, and DSi-related layouts where detected. |
| [PPSSPP](PPSSPP) | PlayStation Portable | User RAM; optional Kernel RAM and Scratchpad; CWCheat aliases. |
| [Snes9x](Snes9x) | Super Nintendo / SFC | WRAM, optional SA-1/SuperFX memory, save/expansion RAM, ROM, and supported coprocessor regions. |
| [Mesen](Mesen) | Multiple 8-/16-bit systems | Active-core memory regions and symbols; retains Host-address symbol conventions for legacy table compatibility. |

## v3.0.0 adapter scan-profile defaults

| Adapter | Pointer mode | `3 Bytes` | Disable Fast Scan |
|---|---|---:|---|
| Eden | Off | No | Not requested |
| Ryubing | Off | No | Not requested |
| Azahar | 32-bit LE | No | Not requested |
| melonDS | 32-bit LE | No | Not requested |
| PPSSPP | 32-bit MIPS LE (Mirror) | No | Not requested |
| Snes9x | Off | Yes | Yes |
| Mesen | Off; 32-bit LE for GBA core | Yes | Yes |

The built-in profiles leave `2/3/4 Byte Big Endian`, `Float Big Endian`, and `Double Big Endian` disabled. “Not requested” means the adapter does not ask EmuRPM to disable Fast Scan; it does not force the CE control on. User choices can change the active settings. See each adapter page for details.

## Detection and maintenance

Each adapter uses emulator-specific evidence rather than one universal signature. Depending on the emulator, this may include module metadata, page-table characteristics, exported APIs, executable headers, runtime memory tables, or memory-region topology.

Adapters also revalidate the process while active. When a game closes, stale game symbols and mapping state are cleared; when a new game or changed memory layout is detected, the adapter can rebuild the mapping.

## Important compatibility notes

- A supported emulator name does not mean every version or fork is guaranteed to work.
- Optional regions may not exist for every title.
- A significant upstream change to internal memory structures may require an adapter update.
- Mesen's symbol-address convention differs from the Guest-native mapping used by other adapters.

See each adapter page for its documented detection approach and region names.
