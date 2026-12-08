# Ryubing Adapter

**English** | [简体中文](CN-Ryubing)

## Platform

Nintendo Switch (64-bit)

## Runtime detection

Uses an x64-assisted virtual-memory region enumerator, groups candidate regions, and validates NSO/module candidates against their surrounding memory layout.

## Documented regions

`NsMain`, `NsHeap` / `NsHeap2..N`, `NsAlias` / `NsAlias2..N`, and optional `NsSubSdk0..N`.

## Adapter notes

The adapter uses a dedicated x64 region-scanning path and module-cluster validation.

## Using the adapter

1. Start Ryubing and load the target game.
2. Attach Cheat Engine to the Ryubing process.
3. Choose **Emulator Memory → Apply Emu Mapping [Ready: Ryubing]** when the adapter is reported ready.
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
| 3 Bytes | Disabled |
| Disable Fast Scan | Not requested by this adapter profile |

The built-in profile also leaves its big-endian and floating-point custom types disabled. These are defaults; user settings and the detected region still matter.

Source: [Ryubing adapter at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/ryubing.lua).

## Related pages

[Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
