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

## Related pages

[Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
