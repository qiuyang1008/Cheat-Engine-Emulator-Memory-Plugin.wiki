# Memory Mapping

**English** | [简体中文](CN-Memory-Mapping)

EmuRPM maps an emulator process's **Host** memory ranges to console-side **Guest** virtual addresses.

- **Host address:** the address used by the emulator process in the Windows process address space.
- **Guest address:** the console-native virtual address exposed to Cheat Engine through EmuRPM.

The mapping lets Cheat Engine use console-side addresses while EmuRPM translates the relevant memory operations to the backing Host ranges.

## Mapping editor fields

| Field | Meaning |
|---|---|
| **Host Base Address** | Start address of the memory block in the emulator process. Supports numeric values and Cheat Engine-resolvable symbols/expressions. |
| **Guest Virtual Start** | Guest virtual address at which the Host block should appear in Cheat Engine. |
| **Region Size** | Number of bytes to map. Leaving it blank uses the mapper's unlimited-range handling, still subject to address-space and overlap checks. |
| **Region Note** | Descriptive text for the region; can also resolve an `EmuNote` global variable. |
| **Enable / Region** | Determines whether the row participates in the active mapping. |

## Number of regions

The editor starts with 12 rows and can expand to 128 mapping regions. This is useful when a console's memory model is split into multiple non-contiguous ranges.

## Address input

Address fields can use:

- Hexadecimal numeric addresses.
- Symbols or expressions resolvable by Cheat Engine.
- Plugin global variables.
- Supported restricted arithmetic expressions.

A value must resolve to a valid address before the mapping can be applied. The editor displays resolved values and skips invalid or overlapping Guest ranges with diagnostic information.

## Preset Vars

The **Preset Vars** button can fill empty fields with variable names such as:

```text
EmuBase1
EmuAddr1
EmuSize1
EmuNote1
```

Subsequent rows use corresponding numbered names. A Lua script or external adapter can provide the actual values.

## Auto Address and manual override

For a built-in adapter:

1. Select **Auto Address** to run detection and preview current region values.
2. Review the detected ranges.
3. Click **Apply** without modifying them to resume adapter-driven automatic mode.
4. To override the adapter, edit one or more rows and click **Apply**.
5. Run **Auto Address** again and apply to return to automatic detection.

The adapter's background timer is paused while a manual override is active.

## 32-bit Pointer Mode and live settings

The selector offers **Auto [Active Mode]**, **Off**, **32-bit LE**, **32-bit MIPS LE (Mirror)**, and **32-bit Big Endian**. Auto displays the effective mode and can use an adapter-provided value or a guarded Guest-layout heuristic. A manual choice takes precedence, can be saved with a per-process manual profile, and applies immediately while mapping is active. It applies to relevant 32-bit Guest pointers; it does not change the Host process pointer width.

While a mapping is active, the six custom value-type toggles, pointer mode, **Disable Fast Scan**, and **Expand 'All' Scan (1B/2B/Custom)** apply immediately. Editing region rows still requires **Apply**. See [Scanning and Value Types](Scanning-and-Value-Types).

## Saved manual profiles

For a process without a built-in adapter, choose **Apply Emu Mapping [Manual Setup]** and define the Guest/Host ranges. Manual configurations are saved by process name and can be auto-applied on later attachments.

## Restore native memory mode

Choose **Emulator Memory → Restore Native Memory Mode** to remove the active mapping and return to normal Cheat Engine process-memory access.

## Configuration checklist

Before applying a mapping, verify:

- Host Base Address resolves to the intended memory block.
- Guest Virtual Start is the intended console address.
- Region Size matches the accessible range, or is intentionally left blank.
- The row is enabled.
- Guest ranges do not overlap.
- Optional regions are actually present in the current game/build.

Next: [Address Compatibility](Address-Compatibility) · [Supported Emulators](Supported-Emulators) · [Troubleshooting](Troubleshooting)
