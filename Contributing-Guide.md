# Contributing Guide

English | [简体中文](CN-Contributing-Guide)

Contributions are welcome, including emulator adapters, language packs, bug reports, documentation improvements, compatibility testing, and code maintenance.

EmuRPM is distributed under **GPL-3.0**. By submitting code, you agree that your contribution may be distributed under the project's license. Submit only code and assets that you created or are authorized to contribute.

## 1. Ways to contribute

| Contribution | Suggested starting point |
|---|---|
| Add support for an emulator | Open an Issue with the emulator name, platform, build, and available memory-model information |
| Fix an adapter | Describe the affected emulator build, observed behavior, logs, and reproduction steps |
| Add or improve a language | Follow [Language Pack Development](Language-Pack-Development) |
| Improve documentation | Open a documentation PR or report unclear/outdated instructions |
| Report a bug | Use the repository Issues page and include the environment details below |
| Suggest a feature | Open an Issue describing the use case, expected behavior, and compatibility impact |

For a new adapter or a change that affects the core architecture, it is helpful to discuss the approach in an Issue before investing in a large implementation.

## 2. Bug-report information

A useful report should include as much of the following as possible:

- EmuRPM version and, if relevant, adapter version;
- Cheat Engine version and whether it is 32-bit or 64-bit;
- emulator name, exact build/version, and process name;
- Windows version and system architecture;
- game or test title, if the issue depends on a particular title;
- whether the issue occurs during attach, game launch, mapping preview, Apply, scanning, writing, or game close;
- exact reproduction steps and expected versus actual behavior;
- relevant EmuRPM log messages and screenshots.

Do not include account credentials, private files, or unrelated personal information. Remove sensitive paths or identifiers from logs before posting.

## 3. Development workflow

A typical GitHub contribution workflow is:

1. Fork the repository.
2. Clone your fork and create a focused branch, for example `fix/azahar-region-detection` or `lang/japanese`.
3. Make a small, reviewable change.
4. Test it in the target Cheat Engine and emulator environment.
5. Commit the change with a clear message.
6. Open a Pull Request against the upstream repository's `main` branch.
7. Describe the change, motivation, test environment, and any known limitations.

Keep unrelated refactoring out of a focused bug-fix or adapter PR. This makes review and regression analysis easier.

## 4. Pull Request checklist

Before submitting, confirm the items relevant to your change.

### Adapter changes

- [ ] The adapter has a unique `id` and returns its adapter table.
- [ ] The required `match`, `start`, `stop`, and `scanOnce` functions are present.
- [ ] Process matching is specific enough to avoid false positives.
- [ ] Host addresses, Guest ranges, sizes, and arithmetic are validated.
- [ ] Preview mode does not accidentally activate a mapping.
- [ ] Game close, game switch, process exit, and adapter stop clean up timers, caches, and owned symbols.
- [ ] The tested emulator build and test scenarios are documented.

### Language-pack changes

- [ ] The file is in `autorun/emurpm/lang/` and returns a valid language table.
- [ ] `code` is unique and `strings` contains the intended translations.
- [ ] Keys and format placeholders match the current English baseline.
- [ ] Manual selection and automatic detection were tested where applicable.
- [ ] `manifest.txt` is updated when the file is part of the distributable updater package.

### Core or updater changes

- [ ] Native memory behavior is restored on all relevant exit and error paths.
- [ ] Process-change and plugin-reload behavior has been checked.
- [ ] Existing adapters and language packs remain loadable.
- [ ] Any changed distributable file has an appropriate manifest entry/version.
- [ ] Compatibility limitations and migration requirements are described.

### Documentation changes

- [ ] English and Simplified Chinese pages are updated together when both exist.
- [ ] Internal Wiki links use valid page slugs.
- [ ] Code examples match the current source and are labeled when they are illustrative.
- [ ] Version-sensitive behavior is identified as such.

## 5. Testing expectations

The repository's adapter behavior depends on emulator internals and game-specific memory layouts. A successful test on one build does not establish compatibility with every build or every game.

For adapter changes, provide a concise test matrix where possible:

| Item | Example |
|---|---|
| Emulator | Eden |
| Emulator build | Exact release or commit |
| Cheat Engine | Version and bitness |
| OS | Windows version and architecture |
| Test content | Game or reproducible test case |
| Scenarios | Attach, launch, map, scan, close, switch game |
| Result | Pass/fail and relevant log excerpt |

If testing is incomplete, state exactly what was and was not tested. Do not describe an untested build as supported.

## 6. Code and compatibility expectations

- Follow the style of nearby Lua code unless a change is specifically intended to improve consistency.
- Prefer narrow changes and existing core helpers over duplicated mapping or hook logic.
- Validate runtime-derived pointers and sizes before using them.
- Avoid stale global symbols and ensure adapter-owned resources are cleaned up.
- Keep normal-operation logging useful but not excessively noisy.
- Do not promise compatibility with future emulator versions based only on one successful build.
- Treat internal helper functions and adapter callbacks as source-level interfaces unless the project publishes a versioned contract.

## 7. Version and manifest updates

The v3.0.0 root `manifest.txt` uses this four-column format:

```text
relative_path_under_autorun|version|category|sha256
```

Current categories are `core`, `lang`, and `adapter`. For each distributed Lua file, keep its version and category accurate and replace its SHA-256 when its contents change. The entry point and core modules use version `3.0.0` in this baseline; the updater uses `2.0.0`. Adapter and language-pack component versions are recorded per file. The updater checks the four-column manifest, validates the downloaded file's Lua syntax, version, and digest, and can only update files listed there.

The v3.0.0 core is split between `autorun/emurpm.lua` and `autorun/emurpm/core/*.lua`. Changes to either require a Cheat Engine restart after installation. See [Installation](Installation) for the v2.x to v3.0.0 manual migration and [Updater Guide](Updater-Guide) for the updater behavior.

## 8. License and attribution

The repository is licensed under GPL-3.0. Ensure that contributed code is original or that you have permission to submit it under a compatible license. Preserve required copyright notices and third-party attributions. Do not copy emulator internals or code from another project without checking its license and attribution requirements.

## 9. Submit a contribution

- [Open an Issue](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/issues)
- [Open a Pull Request](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/pulls)
- [View the repository](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin)

Related: [Developer Guide](Developer-Guide) · [Architecture Overview](Architecture-Overview) · [Adapter Development](Adapter-Development) · [Language Pack Development](Language-Pack-Development)
