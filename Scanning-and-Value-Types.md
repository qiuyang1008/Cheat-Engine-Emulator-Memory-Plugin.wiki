# Scanning and Value Types

**English** | [简体中文](CN-Scanning-and-Value-Types)

EmuRPM integrates with Cheat Engine's memory access APIs so that normal CE workflows can operate on mapped Guest ranges.

## A typical scan

1. Attach CE to the emulator.
2. Apply the adapter mapping.
3. Open **Configure Memory Mapping** and confirm that the relevant region is enabled.
4. Use Cheat Engine's normal first-scan and next-scan workflow.
5. Use Memory Viewer or pointer tools with the mapped address space as appropriate.

The mapped ranges limit the scan to regions exposed by EmuRPM; they do not guarantee that a target value is present in every enabled region.

## Confirm the correct region

A game may use several separate regions, such as main RAM, heap, aliases, linear memory, shared RAM, or expansion memory. Optional regions vary by game and emulator. A value found in one region may not have a corresponding address in another.

## Platform-specific value types

The project includes selected platform-oriented value types:

- `3 Bytes`
- `2 Byte Big Endian`
- `3 Byte Big Endian`
- `4 Byte Big Endian`

Adapters can also select platform-specific scan settings and disable Fast Scan where required by a platform or value layout.

Use the data type that matches the game's actual storage representation. A wrong width or byte order can make a valid value appear not to change.

## 32-bit Guest pointers

`EmuPtr32Mode` is intended for applicable legacy 32-bit Guest address layouts when Cheat Engine itself is 64-bit. It is not a general requirement for ordinary 64-bit Switch pointers and is separate from the emulator process's pointer width.

The normalization logic uses heuristics and guarded cases. It should not be treated as a universal conversion for every 32-bit value or pointer.

## Read/write behavior

EmuRPM checks the complete requested range before translating mapped reads and writes. Certain read-only page writes have conditional support in 64-bit Cheat Engine, but not every protected or GPU-managed page can be modified safely.

A successful external write does not guarantee immediate visual refresh. Emulator-side GPU dirty-page tracking or other bookkeeping may not be updated by an external process write.

## Practical checks

- Confirm the address belongs to an enabled mapped region.
- Match the CE value type to the game's data width and endianness.
- Distinguish Guest addresses from Host addresses.
- Do not assume every pointer is 64-bit or every Guest pointer is 32-bit.
- Validate changes in-game; a changed memory value and a refreshed visual result are not always the same thing.

Related: [Memory Mapping](Memory-Mapping) · [Address Compatibility](Address-Compatibility) · [Troubleshooting](Troubleshooting)
