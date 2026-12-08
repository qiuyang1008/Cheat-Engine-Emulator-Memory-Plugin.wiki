# Eden Adapter

**English** | [简体中文](CN-Eden)

## Platform

Nintendo Switch (64-bit)

## Runtime detection

Parses Switch NSO `MOD0` metadata and dynamic relocation information, then evaluates module clusters and memory-region layout.

## Documented regions

`NsMain`, `NsHeap` / `NsHeap2..N`, `NsAlias` / `NsAlias2..N`, and optional `NsSubSdk0..N`.

## Adapter notes

The adapter detects Unity/Unreal Engine signatures and adjusts heap-gap merging. The merge threshold can be customized in adapter settings.

## Using the adapter

1. Start Eden and load the target game.
2. Attach Cheat Engine to the Eden process.
3. Choose **Emulator Memory → Apply Emu Mapping [Ready: Eden]** when the adapter is reported ready.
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

Source: [Eden adapter at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/eden.lua).

## Related pages

[Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
