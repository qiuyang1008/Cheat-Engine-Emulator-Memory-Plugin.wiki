# Mesen Adapter

**English** | [简体中文](CN-Mesen)

## Platform

NES/FDS, SNES, GBA, GB/GBC, SMS/Game Gear, PCE/CD/Arcade, and WonderSwan cores

## Runtime detection

Analyzes `MesenCore` memory API wrappers/dispatch code and the runtime memory table, with hardware-memory-size checks for the active console core.

## Documented regions

Platform-dependent system RAM, save RAM, ROM, and selected expansion/graphics memory. Documented examples include NES/FDS/MMC5 memory, GB HRAM, SNES SA-1/SuperFX memory, and PCE CD/Arcade Card memory.

## Adapter notes

Mesen intentionally retains Host-address symbols such as `SnesWRAM` and `GameRAM` for compatibility with existing `.ct` tables. Do not assume it follows the Guest-native symbol convention used by other adapters.

## Using the adapter

1. Start Mesen and load the target game.
2. Attach Cheat Engine to the Mesen process.
3. Choose **Emulator Memory → Apply Emu Mapping [Ready: Mesen]** when the adapter is reported ready.
4. Open **Configure Memory Mapping** and confirm that the required region is present and enabled.
5. Use the mapped addresses in Cheat Engine.

The adapter periodically checks the active process. Game changes or memory-layout changes can cause the mapping to be rebuilt. Region availability can vary by game and build.

## Symbols and address conventions

Where the adapter uses Guest-native mapping, corresponding Guest and Host symbols may be available. Check the actual symbols shown by the running adapter rather than assuming every optional region is present.

See [Address Compatibility](Address-Compatibility) for the difference between address-layout compatibility and cheat-command translation.

## Scan-profile defaults (v3.0.0)

The active Mesen core selects the profile:

| Setting | Adapter default |
|---|---|
| 3 Bytes | Enabled |
| Disable Fast Scan | Enabled |
| 32-bit Pointer Mode | Off for listed cores; 32-bit LE for GBA |

The other big-endian and floating-point custom types are disabled by the built-in profiles. These are defaults; user settings and the detected region still matter.

Source: [Mesen adapter at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/mesen.lua).

## Related pages

[Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
