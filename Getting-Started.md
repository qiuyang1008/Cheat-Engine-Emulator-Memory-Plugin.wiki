# Getting Started

**English** | [简体中文](CN-Getting-Started)

This page takes you from installation to your first mapped memory scan.

## Before you begin

- Install Cheat Engine.
- Install one of the supported emulators and have a game ready to run.
- Download the EmuRPM release ZIP from the [Releases page](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases).
- Make sure you can identify the emulator process in Cheat Engine's process list.

The Wiki does not define a universal minimum Cheat Engine or emulator version. Adapter compatibility depends on the actual emulator build and its memory structures.

## 1. Install the plugin

1. Close Cheat Engine.
2. Extract `emurpm.lua` and the `emurpm` folder from the release package.
3. Copy both into `Cheat Engine/autorun/`.
4. Confirm that `emurpm.lua` is directly inside `autorun`, not inside an extra nested folder.
5. Start Cheat Engine again.

See [Installation](Installation) for the full directory layout and update/removal notes.

## 2. Attach to the emulator

1. Start the emulator.
2. Start a game and let it reach a state where its memory is initialized.
3. In Cheat Engine, attach to the emulator process.
4. Open the **Emulator Memory** menu.

## 3. Apply the detected mapping

Choose `Apply Emu Mapping [Ready: <Emulator>]`. The adapter should perform its detection pass and apply the regions it can validate for the current process and game.

If the menu does not show a ready adapter, see [Troubleshooting](Troubleshooting).

## 4. Inspect the mapped regions

Open **Configure Memory Mapping**. Review the detected region list and confirm that the region you intend to use is enabled. Use **Auto Address** to run a detection pass and preview the adapter's current results.

Region availability is game-dependent. Do not assume that every optional region exists in every game.

## 5. Scan in Cheat Engine

Use the normal Cheat Engine scan workflow against the mapped process. EmuRPM exposes mapped Guest ranges through the memory API integration, so the scan operates on the mapped address space rather than requiring you to manually translate each result from a Host base address.

See [Scanning and Value Types](Scanning-and-Value-Types) for platform-specific data types and pointer notes.

## 6. Restore native memory access

To stop using the mapping layer and return to normal Cheat Engine process-memory access, choose **Emulator Memory → Restore Native Memory Mode**.

## Optional: auto-apply on attach

Open **Configure Memory Mapping** and enable **Auto-apply mapping on process attach** to activate the mapping automatically when attaching to a matching process.

## Optional: enable diagnostics

Open **About & Updates** and enable **Enable Debug Log** when troubleshooting. Logging is quiet by default.

Next: [User Guide](User-Guide) · [Memory Mapping](Memory-Mapping) · [Troubleshooting](Troubleshooting)
