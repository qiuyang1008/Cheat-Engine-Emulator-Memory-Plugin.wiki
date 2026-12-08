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

## Six custom value types

The mapping form can enable these types:

| Type | Stored size / behavior |
|---|---|
| `3 Bytes` | Three-byte value. |
| `2 Byte Big Endian` | Two-byte big-endian integer. |
| `3 Byte Big Endian` | Three-byte big-endian integer. |
| `4 Byte Big Endian` | Four-byte big-endian integer. |
| `Float Big Endian` | Four-byte IEEE-754 single-precision float with big-endian byte order. |
| `Double Big Endian` | Eight-byte big-endian stored Double representation, with the CE conversion caveat below. |

These types must be enabled in the mapping configuration. Adapters can provide platform defaults. A wrong width or byte order can make a valid value appear not to change.

### Double Big Endian precision

The stored value occupies 8 bytes and is converted using big-endian byte order. The custom type sets CE's `UsesFloat = 1`, so the conversion path passes through CE's 32-bit floating-point custom-type interface. It is therefore **not** equivalent to full 64-bit Double-precision scanning or editing in CE; conversion to single precision can lose precision.

A **Value Between** scan with a suitable tolerance may help locate values when appropriate, but it cannot restore precision lost in the 32-bit interface. The conversion implementation uses SSE registers and local stack storage rather than shared global conversion buffers. This is not a claim that every scan callback or plugin operation is thread-safe.

## Expand 'All' Scan

**Expand 'All' Scan (1B/2B/Custom)** is an optional global preference and is disabled by default. While enabled with mapping active, it temporarily enables Cheat Engine's **Byte**, **2 Bytes**, and **Custom types** entries in the `All` scan settings. This can help search for values stored as 1-byte, 2-byte, 3-byte, or custom big-endian types.

Before changing CE's settings, EmuRPM records the original flags. Unchecking the option or disabling mapping runs the restoration logic. A recovery record is saved so the next Cheat Engine startup can attempt to restore the flags after an abnormal exit. Restoration depends on CE exposing the settings and the recovery path succeeding; it is not an unconditional guarantee.

The extension changes which types are included in `All`; it does not promise faster scans.

## 32-bit Pointer Mode

The **32-bit Pointer Mode** selector offers **Auto [Active Mode]**, **Off**, **32-bit LE**, **32-bit MIPS LE (Mirror)**, and **32-bit Big Endian**. Auto displays the effective mode and can use an adapter-provided mode or a guarded Guest-layout heuristic. A manual selection overrides that result and can be saved with a per-process manual profile. The selection applies immediately while mapping is active.

These modes are for applicable 32-bit Guest pointer layouts. They do not change the Host process pointer width and are not a general setting for ordinary 64-bit Switch pointers. Address normalization uses heuristics and should not be assumed correct for every arbitrary 32-bit value. See [User Guide](User-Guide) for live-setting behavior.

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
