# Installation, Update, and Removal

**English** | [简体中文](CN-Installation)

## Download

Download the latest available release ZIP from the [EmuRPM Releases page](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/releases).

The release package contains the core script and the `emurpm` resource folder. You can also use **Code → Download ZIP** in the repository, but in that case copy the contents of its `autorun/` directory into Cheat Engine's `autorun/` directory.

## Install

1. Exit Cheat Engine.
2. Extract the package.
3. Copy `emurpm.lua` and the complete `emurpm` folder into `Cheat Engine/autorun/`.
4. Start Cheat Engine.

Expected layout:

```text
Cheat Engine/
└── autorun/
    ├── emurpm.lua
    └── emurpm/
        ├── updater.lua
        ├── lang/
        │   ├── en.lua
        │   └── zh_cn.lua
        └── adapters/
            ├── azahar.lua
            ├── eden.lua
            ├── melonds.lua
            ├── mesen.lua
            ├── ppsspp.lua
            ├── ryubing.lua
            └── snes9x.lua
```

Do not place the files in `autorun/autorun/` or leave them nested inside the ZIP's outer folder.

## Verify the installation

After restarting Cheat Engine, the top menu bar should contain **Emulator Memory**. The menu provides access to mapping actions and configuration.

If the menu is missing:

- Recheck the directory structure.
- Confirm that `emurpm.lua` is directly inside `autorun/`.
- Confirm that the `emurpm/` folder was copied in full.
- Restart Cheat Engine after correcting the files.

## Update

EmuRPM includes an incremental updater. It checks for updates without automatically downloading and overwriting files. User-initiated update actions are available through **About & Updates**.

The updater checks Lua syntax before installation and uses temporary/backup-file replacement with rollback on replacement failure. Adapter and language-pack updates can be hot-reloaded; core-engine updates request a Cheat Engine restart.

For manual updates, close Cheat Engine first and replace the project files with the files from the new release. Keeping a backup of the existing `emurpm/` folder is recommended.

## Remove

1. Close Cheat Engine.
2. Remove the EmuRPM-owned `emurpm.lua` file from `Cheat Engine/autorun/`.
3. Remove the EmuRPM-owned `emurpm/` directory.
4. Restart Cheat Engine.

Do not delete unrelated files from the `autorun/` directory.

## Related pages

[Getting Started](Getting-Started) · [User Guide](User-Guide) · [Troubleshooting](Troubleshooting)
