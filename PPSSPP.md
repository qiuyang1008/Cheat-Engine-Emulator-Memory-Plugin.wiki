# PPSSPP Adapter

**English** | [简体中文](CN-PPSSPP)

## Platform

PlayStation Portable (32-bit MIPS Guest)

## Runtime detection

Queries the emulator's memory-base pointer through its window-message interface (`0xB118`). If the route is unavailable or fails validation, it falls back to process-memory topology checks.

## Documented regions

`UserRAM (0x08800000)`, optional `KernelRAM` and `Scratchpad`; `CW` / `CWBase` aliases are registered for CWCheat-oriented address use.

## Adapter notes

The adapter validates common user-RAM size layouts before using the detected range.

## Using the adapter

1. Start PPSSPP and load the target game.
2. Attach Cheat Engine to the PPSSPP process.
3. Choose **Emulator Memory → Apply Emu Mapping [Ready: PPSSPP]** when the adapter is reported ready.
4. Open **Configure Memory Mapping** and confirm that the required region is present and enabled.
5. Use the mapped addresses in Cheat Engine.

The adapter periodically checks the active process. Game changes or memory-layout changes can cause the mapping to be rebuilt. Region availability can vary by game and build.

## Symbols and address conventions

Where the adapter uses Guest-native mapping, corresponding Guest and Host symbols may be available. Check the actual symbols shown by the running adapter rather than assuming every optional region is present.

See [Address Compatibility](Address-Compatibility) for the difference between address-layout compatibility and cheat-command translation.

## Scan-profile defaults (v3.0.0)

| Setting | Adapter default |
|---|---|
| 32-bit Pointer Mode | 32-bit MIPS LE (Mirror) |
| 3 Bytes | Disabled |
| Disable Fast Scan | Not requested by this adapter profile |

The built-in profile also leaves its big-endian and floating-point custom types disabled. These are defaults; user settings and the detected region still matter.

Source: [PPSSPP adapter at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/ppsspp.lua).

## Related pages

[Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
