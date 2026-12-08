# Updater Guide

**English** | [简体中文](CN-Updater-Guide)

The updater in the v3.0.0 source baseline is version 2.0.0. It is optional and uses the repository and branch configured by the core; in this tag the updater's `BRANCH` value is `main`. This describes the implementation at the tag, not a guarantee that the remote branch remains unchanged.

## Checking and installation

- The optional startup check runs in a background thread and only marks the menu/About area when an update is available. It does not download or overwrite files automatically.
- Use **About & Updates → Check for Updates** to review available file changes. The updater asks for confirmation before downloading and installing.
- It compares manifest versions with local file versions and considers missing files as new files. Version comparison uses the numeric major/minor/patch components.

## Manifest and validation

The current manifest format is:

```text
relative_path_under_autorun|version|category|sha256
```

Categories in the v3.0.0 manifest are `core`, `lang`, and `adapter`. The digest is a 64-character hexadecimal SHA-256. Paths are restricted to `emurpm.lua` and Lua files below `emurpm/`.

The updater tries GitHub Raw first and jsDelivr second, using the configured branch. Before installation it checks that the response parses as Lua, that the embedded file version is not older than the manifest version, and that the SHA-256 matches after CRLF line endings are normalized to LF. These checks detect many file and transfer mismatches; they do not prove that an update is compatible with every environment.

## New directories and file replacement

Updater 2.0.0 can receive new nested Lua files. Before writing files, it attempts to create missing parent directories one level at a time, first through Windows `kernel32.CreateDirectoryW` and then through `lfs.mkdir` as a fallback. The updater still needs write access to the Cheat Engine `autorun/` tree, and filesystem or permission errors can prevent installation.

Validated downloads are staged as temporary files. Existing files are renamed to `.bak` files before replacement; if a commit step fails, the updater attempts to restore the prior files and logs rollback errors. This is a best-effort recovery path, not a guarantee against every disk or permission failure.

## Reload and restart requirements

| Updated files | Result |
|---|---|
| Adapter files | The updater calls **Reload Plugins** after a successful update. |
| Language packs | The updater calls **Reload Plugins** and reapplies translations. |
| `emurpm.lua` or any file under `emurpm/core/` | The updater asks for a full Cheat Engine restart. |
| `emurpm/updater.lua` | The updater treats this as a core update and asks for a restart. |

**Reload Plugins** reloads language packs, adapters, and the optional updater. It does not reload the core modules or their active memory hooks.

## Upgrading from v2.x

For the initial v2.x to v3.0.0 layout migration, download the v3.0.0 Release ZIP manually. Exit Cheat Engine, extract and copy `emurpm.lua` plus the complete `emurpm/` directory into `Cheat Engine/autorun/`, overwrite the old EmuRPM files, then restart Cheat Engine. v3.0.0 moves the core into `emurpm/core/`; the old v2.x installation does not contain this directory. Do not rely on the v2.x updater to perform this first structural migration.

See [Installation](Installation) for the complete directory layout and [Troubleshooting](Troubleshooting) for update and permission issues.

## Source references

- [`updater.lua` at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/updater.lua)
- [`manifest.txt` at v3.0.0](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)
- [Installation](Installation)
