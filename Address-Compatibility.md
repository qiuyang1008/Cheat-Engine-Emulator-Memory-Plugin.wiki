# Address Compatibility

**English** | [简体中文](CN-Address-Compatibility)

EmuRPM exposes selected emulator memory through console-native Guest address ranges. This makes it possible to refer to familiar console-side addresses in Cheat Engine and, where layouts match, compare or reuse the address with an established cheat-code workflow.

## Address layout compatibility

The README identifies support for mapping common address conventions used by:

| Ecosystem / format | What EmuRPM supports |
|---|---|
| Atmosphère (Nintendo Switch) | `[040]`, `[041]`, and `[042]` address layouts |
| CWCheat (PSP) | CWCheat-oriented address use; PPSSPP also registers `CW` / `CWBase` aliases |
| ARDS-style (Nintendo DS) | Address-layout mapping |
| PAR-style (SNES) | PAR-style address ranges |

This describes address layout compatibility only.

## What it does not mean

EmuRPM does **not** automatically convert every cheat-code format into Cheat Engine table syntax. It does not translate all format-specific:

- Commands and write operations.
- Conditional codes.
- Button activators.
- Encryption or decryption schemes.
- Code handlers or execution semantics.

A cheat code may contain logic beyond a raw memory address. Mapping an address range does not reproduce that logic.

## Emulator and extension compatibility

Automatic region detection depends on emulator-specific runtime structures, signatures, and APIs. Some Host allocation changes can be handled when the adapter can still recognize the relevant structures. Major internal layout changes can require an adapter update, and a new emulator fork is not automatically supported just because it shares an upstream codebase.

Third-party adapters use the current source-level adapter convention; EmuRPM does not provide a separately versioned, compatibility-guaranteed SDK. Extensions that depend on internal core functions or UI state may need changes when the core implementation changes. See [Adapter Development](Adapter-Development) and [API and Global Variables](API-and-Global-Variables).

The limitations of the **Double Big Endian** custom type and of writes to protected or GPU-managed pages are documented in [Scanning and Value Types](Scanning-and-Value-Types) and [Troubleshooting](Troubleshooting).

## Guest and Host symbols

For Guest-native adapters, the project may register both Guest-side symbols and corresponding Host-side symbols where available.

Example:

- `NsMain` — Guest address for the Switch main region.
- `NsMainHost` — backing Host address in the emulator process.

The exact symbols vary by adapter and available regions.

## Mesen exception

Mesen intentionally retains host-address symbols such as `SnesWRAM` and `GameRAM` to maintain compatibility with existing `.ct` tables. Do not assume every adapter follows the same symbol-address convention.

## Recommended workflow

1. Identify the address format used by the reference cheat or table.
2. Confirm that the relevant emulator adapter exposes a compatible region.
3. Check the region and symbol in **Configure Memory Mapping**.
4. Use the Guest address in Cheat Engine only where the layout is confirmed compatible.
5. Treat conditions, commands, encryption, and handlers as separate format-specific logic.

Related: [Supported Emulators](Supported-Emulators) · [Memory Mapping](Memory-Mapping) · [Scanning and Value Types](Scanning-and-Value-Types)
