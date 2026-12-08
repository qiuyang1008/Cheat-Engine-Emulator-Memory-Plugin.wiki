# melonDS Adapter

**English** | [简体中文](CN-melonDS)

## Platform

Nintendo DS / DSi (32-bit ARM Guest)

## Runtime detection

Validates NDS header fields and ARM9 entry-point data against candidate RAM regions, and handles the emulator's unified memory-pool layout.

## Documented regions

`MainRAM (0x02000000)`, optional `SharedWRAM`, `ARM7WRAM`, `DTCM`, and `CartROM`; DSi-related layouts may also be identified.

## Adapter notes

The documented main Guest RAM base is `0x02000000`. Optional regions depend on the running title and emulator layout.

## Using the adapter

1. Start melonDS and load the target game.
2. Attach Cheat Engine to the melonDS process.
3. Choose **Emulator Memory → Apply Emu Mapping [Ready: melonDS]** when the adapter is reported ready.
4. Open **Configure Memory Mapping** and confirm that the required region is present and enabled.
5. Use the mapped addresses in Cheat Engine.

The adapter periodically checks the active process. Game changes or memory-layout changes can cause the mapping to be rebuilt. Region availability can vary by game and build.

## Symbols and address conventions

Where the adapter uses Guest-native mapping, corresponding Guest and Host symbols may be available. Check the actual symbols shown by the running adapter rather than assuming every optional region is present.

See [Address Compatibility](Address-Compatibility) for the difference between address-layout compatibility and cheat-command translation.

## Scan-profile defaults (v3.0.0)

| Setting | Adapter default |
|---|---|
| 32-bit Pointer Mode | 32-bit LE |
| 3 Bytes | Disabled |
| Disable Fast Scan | Not requested by this adapter profile |

The built-in profile also leaves its big-endian and floating-point custom types disabled. These are defaults; user settings and the detected region still matter.

Source: [melonDS adapter at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/melonds.lua).

## Related pages

[Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
