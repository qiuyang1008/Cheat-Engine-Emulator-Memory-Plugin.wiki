# Troubleshooting and FAQ

**English** | [简体中文](CN-Troubleshooting)

This page covers checks that can be performed without assuming a specific emulator build or game.

## The Emulator Memory menu does not appear

1. Confirm that `emurpm.lua` is directly inside `Cheat Engine/autorun/`.
2. Confirm that the complete `emurpm/` folder is present.
3. Restart Cheat Engine after installing or replacing files.
4. Check that the files were not copied into an extra nested directory.

See [Installation](Installation).

## A core module fails to load

Check that the complete v3.0.0 directory exists under `Cheat Engine/autorun/emurpm/core/` and that the five files are named `i18n.lua`, `hooks.lua`, `types.lua`, `mapper.lua`, and `ui.lua`. Recopy the complete release folder and restart Cheat Engine. If the error remains, enable **Enable Debug Log** in **About & Updates** and include the exact load error in a report.

## No adapter is shown as Ready

1. Confirm that Cheat Engine is attached to the emulator process, not the game launcher or another helper process.
2. Start the game and allow its memory to initialize.
3. Open **Configure Memory Mapping** and run **Auto Address**.
4. Enable **Enable Debug Log** in **About & Updates** and review the diagnostic output.
5. Check the relevant emulator page for the documented detection approach.

A process name alone does not guarantee that the adapter can validate the expected runtime structures.

## A region I expected is missing

- Some regions are optional and game-dependent.
- Confirm that the game and emulator build expose the relevant memory layout.
- Review the adapter page and inspect the current results in **Configure Memory Mapping**.
- Do not manually assume a missing region's Host base address.

## Addresses or scan results look incorrect

- Confirm that you are using the Guest address where expected, not the Host address.
- Confirm that the relevant region is enabled.
- Check the selected value type, byte width, and endianness.
- Review whether the adapter uses Guest-native symbols or Host-address symbols. Mesen intentionally differs from the Guest-native convention.
- Verify the game state and repeat the scan after the value has changed in-game.

## Manual mapping is rejected or behaves unexpectedly

Check the following:

- Host Base Address and Guest Virtual Start resolve correctly.
- Region Size is valid, or intentionally blank.
- The row is enabled.
- Guest ranges do not overlap.
- The configured range does not exceed the intended address-space boundaries.
- Expressions and global variables resolve to the intended values.

Invalid or overlapping rows may be skipped with diagnostic information.

## A write succeeds but the game image does not refresh

External memory writes may bypass emulator-side bookkeeping, including GPU dirty-page tracking. A successful write does not guarantee that every GPU-rendered texture or effect refreshes immediately.

Some read-only page write handling is conditional and limited. EmuRPM does not guarantee that every protected or GPU-managed page can be modified safely.

## The updater cannot create a folder or install a file

Confirm that Cheat Engine can write under its `autorun/` directory. Updater 2.0.0 attempts to create missing parent folders with Windows `CreateDirectoryW` and then `lfs.mkdir`, but filesystem or permission errors can still stop installation. For an initial v2.x to v3.0.0 migration, use the manual steps in [Installation](Installation). For other failures, use the Release ZIP if needed and review the updater log.

## Cheat Engine's `All` scan settings were not restored

After an abnormal exit, EmuRPM attempts recovery during the next Cheat Engine startup. Open Cheat Engine's scan settings and check **Byte**, **2 Bytes**, and **Custom types**. If recovery did not apply, set them to the values you want manually. The recovery path depends on CE settings access and is not guaranteed in every environment.

## Where can I find logs?

Open **About & Updates** and enable **Enable Debug Log**. Reproduce the issue and include the relevant log excerpt when opening an [Issue](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/issues). Avoid posting unrelated personal paths or sensitive information.

## What information should a bug report include?

- EmuRPM core version and adapter version, if known.
- Emulator name and exact build/version.
- Cheat Engine version and process architecture, if relevant.
- Game title and whether it was running/loading/closed.
- The action taken and the expected vs. actual result.
- Relevant debug-log excerpt.
- A screenshot of the mapping window with any private information removed.

Related: [Getting Started](Getting-Started) · [Memory Mapping](Memory-Mapping) · [Supported Emulators](Supported-Emulators)
