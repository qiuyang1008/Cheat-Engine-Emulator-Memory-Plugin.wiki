# EmuRPM Wiki Developer Expansion v1 — Import Notes

This is an **incremental Wiki update package**. It does not contain the existing user-guide pages.

## Files included

Copy the contents of the `wiki/` directory into the root of your existing local Wiki clone.

New pages:
- `Architecture-Overview.md`
- `CN-Architecture-Overview.md`
- `Adapter-Development.md`
- `CN-Adapter-Development.md`
- `Language-Pack-Development.md`
- `CN-Language-Pack-Development.md`
- `Contributing-Guide.md`
- `CN-Contributing-Guide.md`

Updated existing pages (overwrite these):
- `Developer-Guide.md`
- `CN-Developer-Guide.md`
- `_Sidebar.md`

## GitHub Desktop workflow

1. Download and extract this ZIP.
2. Open your existing local `EmuRPM-Wiki` clone.
3. Copy every file inside this package's `wiki/` directory into the root of that clone.
4. Allow overwrite for the three updated files listed above.
5. Return to GitHub Desktop and review the changed/new files.
6. Use a commit message such as `Expand bilingual developer documentation`.
7. Click **Commit to main** (or your current default branch), then **Push origin**.
8. Open the Wiki pages and verify the new Developer Center links.

Do not copy the whole `wiki` folder as a nested subfolder. Copy its contents into the Wiki repository root.

## Source baseline and scope

The developer documentation is based on the repository's public `main` branch at core version `2.1.0`, including the current adapter registration, region synchronization, language loader, and `manifest.txt` format. Adapter callbacks and helpers are described as current source-level interfaces, not as a stable/versioned SDK.

The package does not modify the project's source code, `manifest.txt`, release package, or updater.
