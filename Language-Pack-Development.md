# Language Pack Development

English | [简体中文](CN-Language-Pack-Development)

EmuRPM language packs are Lua modules discovered from `autorun/emurpm/lang/` by `core/i18n.lua`. A language pack provides metadata for language selection and a `strings` table for UI text.

## 1. File location and loading rules

Create a Lua file in:

```text
autorun/emurpm/lang/
```

For example:

```text
autorun/emurpm/lang/ja.lua
```

The current language module:

1. Enumerates `*.lua` files in the language directory.
2. Loads and executes each file.
3. Accepts a returned table when `code` is a string and `strings` is a table.
4. Normalizes `code` to lower case and supplies defaults for missing `name` and `version`.
5. Sorts the language list with English first, then other codes alphabetically.

A file that does not return the expected table is not registered.

## 2. Language-pack structure

The current English pack uses this structure:

```lua
return {
    code        = "en",
    name        = "English",
    version     = "1.0.0",
    winLangIds  = { 0x09 },
    ceFolderPat = { "en_", "en-", "english" },
    strings     = {
        menu_root = "Emulator Memory",
        -- Keep the remaining UI keys from the English baseline.
    }
}
```

| Field | Required | Purpose |
|---|---:|---|
| `code` | Yes | Unique locale identifier; the core normalizes it to lower case |
| `name` | Recommended | Human-readable name shown in the language menu |
| `version` | Recommended | Language-pack version; defaults to `1.0.0` |
| `winLangIds` | No | Windows primary language IDs used during automatic detection |
| `ceFolderPat` | No | Case-insensitive substrings matched against the Cheat Engine translation-folder path |
| `strings` | Yes | Table of translation keys and translated strings |

Choose a locale code that is stable and unambiguous, such as `ja`, `fr`, or `zh_tw`. Keep the filename and `code` consistent to make maintenance easier.

## 3. Translation fallback behavior

The current UI translation function `emurpm.T(key, ...)` checks:

1. The active language pack;
2. The English language pack;
3. The core's built-in English fallback table;
4. The key itself, if no translation exists.

Adapters can use `emurpm.TF(key, fallbackEn, ...)`. It checks the active pack, the English pack, then the supplied English fallback, and finally the key.

Missing keys therefore do not normally prevent a language pack from loading. However, a complete translation is strongly recommended. Use `en.lua` as the key baseline and keep every shipped language pack aligned with the current UI.

## 4. Automatic language detection

When the user selects `Auto (CE / System)`, the current detection order is:

1. Match `ceFolderPat` against the path returned by Cheat Engine's translation-folder function.
2. If the Simplified Chinese pack is present, inspect the first CE main-menu caption for CJK characters as a compatibility heuristic.
3. Query the Windows user UI language and compare its primary language ID with each pack's `winLangIds`.
4. Fall back to English when no match is found.

Manual selection is also supported and is saved in the EmuRPM settings. Do not use broad `ceFolderPat` fragments that could match unrelated language folders. Add Windows language IDs only when they correctly identify the intended locale.

## 5. Translation quality requirements

When adding or updating a language:

- Preserve every key name from the current English baseline unless a key has intentionally been removed from the UI.
- Translate the value, not the key.
- Preserve format placeholders exactly. For example, `%s`, `%d`, and their order must match the English string.
- Preserve technical identifiers, file names, API names, Lua expressions, and product names.
- Keep punctuation and line breaks appropriate for the target language.
- Avoid adding formatting directives that are not present in the source string.
- Use UTF-8 text and ensure the Lua file parses in the Cheat Engine Lua environment.
- Keep terminology consistent across menus, status labels, warnings, and logs.

A missing key falls back to English, but a mismatched format placeholder can still produce an incorrect message. Review all strings containing `%` carefully.

## 6. Validation checklist

Before submitting a language pack:

1. Compare its key list with `en.lua`.
2. Check that all format placeholders match the English baseline.
3. Confirm the file returns a table with valid `code` and `strings`.
4. Restart Cheat Engine and confirm the language appears in the EmuRPM language menu.
5. Test manual language selection.
6. Test automatic selection using the intended CE translation folder or Windows UI language.
7. Review the configuration form, menu items, status messages, About window, updater messages, and adapter logs.
8. Confirm that a missing translation falls back cleanly to English rather than breaking the UI.

Language packs can be reloaded with **About & Updates → Reload Plugins**. This reloads the language files and reapplies UI translations; it does not reload the core modules.

## 7. Update manifest

If the language pack is distributed through the repository's incremental updater, add it to the root `manifest.txt` using the current four-column format:

```text
emurpm/lang/ja.lua|1.0.0|lang|<64-character SHA-256>
```

The path is relative to the Cheat Engine `autorun/` directory. Replace the illustrative digest with the actual lowercase SHA-256 of the file, and keep the manifest version aligned with the language pack's `version` field.

## 8. Source references

- [English baseline: `en.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/lang/en.lua)
- [Simplified Chinese pack: `zh_cn.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/lang/zh_cn.lua)
- [Language loader and selection logic: `core/i18n.lua`](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/core/i18n.lua)
- [Update manifest](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)

Related: [Architecture Overview](Architecture-Overview) · [Adapter Development](Adapter-Development) · [Contributing Guide](Contributing-Guide)
