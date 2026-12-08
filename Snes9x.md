# Snes9x Adapter

**English** | [简体中文](CN-Snes9x)

## Platform

Super Nintendo / SFC (32-bit and 64-bit builds)

## Runtime detection

Scans and cross-validates runtime `Map` / `WriteMap` structures with SNES memory-map and ROM-header information.

## Documented regions

`SnesWRAM (0x7E0000)`; `SnesBWRAM (0x400000)` when SA-1 is detected; `SnesFxRAM (0x700000)` when SuperFX is detected. Optional save RAM, ROM, and CX4/OBC1 coprocessor regions.

## Adapter notes

The adapter applies SNES-specific scan settings, including 3-byte values and Fast Scan handling.

## Using the adapter

1. Start Snes9x and load the target game.
2. Attach Cheat Engine to the Snes9x process.
3. Choose **Emulator Memory → Apply Emu Mapping [Ready: Snes9x]** when the adapter is reported ready.
4. Open **Configure Memory Mapping** and confirm that the required region is present and enabled.
5. Use the mapped addresses in Cheat Engine.

The adapter periodically checks the active process. Game changes or memory-layout changes can cause the mapping to be rebuilt. Region availability can vary by game and build.

## Symbols and address conventions

Where the adapter uses Guest-native mapping, corresponding Guest and Host symbols may be available. Check the actual symbols shown by the running adapter rather than assuming every optional region is present.

See [Address Compatibility](Address-Compatibility) for the difference between address-layout compatibility and cheat-command translation.

## Scan-profile defaults (v3.0.0)

| Setting | Adapter default |
|---|---|
| 32-bit Pointer Mode | Off |
| 3 Bytes | Enabled |
| Disable Fast Scan | Enabled |

The profile leaves the big-endian and floating-point custom types disabled. These are defaults; user settings and the detected region still matter.

Source: [Snes9x adapter at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/snes9x.lua).

## Related pages

[Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
