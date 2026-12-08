# User Guide

**English** | [简体中文](CN-User-Guide)

## Main menu

The **Emulator Memory** menu is the main entry point for EmuRPM.

| Action | Purpose |
|---|---|
| `Apply Emu Mapping [Ready: <Emulator>]` | Starts the ready adapter and applies its detected mapping. |
| **Apply Emu Mapping [Manual Setup]** | Opens the manual mapping workflow for a process without a built-in adapter. |
| **Configure Memory Mapping** | Reviews and edits mapping regions and related settings. |
| **Restore Native Memory Mode** | Removes the active mapping layer and restores normal CE memory access. |

The **About & Updates** area contains update controls and the debug-log option.

## Typical workflow

1. Start the emulator and load a game.
2. Attach Cheat Engine to the emulator process.
3. Apply the ready adapter from **Emulator Memory**.
4. Open **Configure Memory Mapping** and review the detected regions.
5. Enable any optional region required by your task.
6. Scan or inspect memory using normal Cheat Engine tools.
7. Restore native memory mode when you no longer need the mapping.

## Automatic and manual modes

For supported emulators, **Auto Address** runs a detection pass and previews the adapter's current regions.

- Click **Apply** without changing the configuration to resume adapter-driven automatic mode.
- Edit one or more rows and click **Apply** to use a manual override.
- In manual override mode, the adapter's background timer is paused so that it does not overwrite the custom values.
- Run **Auto Address** again and apply to return to automatic detection.

## 32-bit Pointer Mode

The selector offers **Auto [Active Mode]**, **Off**, **32-bit LE**, **32-bit MIPS LE (Mirror)**, and **32-bit Big Endian**. Auto displays the current effective mode and can use an adapter-provided mode or a guarded Guest-layout heuristic. A manual selection overrides the adapter/automatic result and can be saved with a per-process manual profile. Changes take effect immediately while mapping is active. These choices apply to relevant 32-bit Guest pointer layouts; they do not change the Host process pointer width and are not a general setting for 64-bit Switch pointers.

## Live scan settings

While mapping is active, the six custom value-type toggles, **32-bit Pointer Mode**, **Disable Fast Scan**, and **Expand 'All' Scan (1B/2B/Custom)** take effect immediately. Editing a memory-region row still requires **Apply**.

The editor starts with 12 rows and can expand to a maximum capacity of 128. Address validation, region conflicts, and available address space still determine which rows can be applied. See [Scanning and Value Types](Scanning-and-Value-Types) for custom-type precision and `All`-scan behavior.

## Automatic application on process attach

The **Auto-apply mapping on process attach** option allows a matching process to receive its saved/available mapping automatically when attached. Confirm the mapping in the configuration window before relying on it for a particular game.

## Diagnostic logging

Logging is quiet by default. When reporting an issue, enable **Enable Debug Log** in **About & Updates**, reproduce the issue, and include the relevant log output in the issue report. Remove unrelated personal paths or sensitive information before sharing logs.

## Related pages

[Memory Mapping](Memory-Mapping) · [Scanning and Value Types](Scanning-and-Value-Types) · [Supported Emulators](Supported-Emulators) · [Troubleshooting](Troubleshooting)
