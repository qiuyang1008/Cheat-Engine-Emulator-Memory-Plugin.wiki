# Adapter Development

English | [简体中文](CN-Adapter-Development)

This guide describes the adapter convention in the repository's Git tag `v3.0.0`. The convention is source-level integration, not a stable, separately versioned adapter SDK. Check the exact source revision you target before relying on a signature.

## 1. Before writing an adapter

Read at least:

- `autorun/emurpm.lua`, especially adapter registration, process detection, region synchronization, and process-change cleanup.
- One existing adapter that is technically similar to the target emulator.
- The target emulator's source code or reliable runtime documentation for its memory model.

Choose an adapter name and a unique, lower-case `id`. Prefer an adapter-specific structural signature over a loose process-name match. A false positive can map unrelated memory and produce misleading scan results.

## 2. File location and module loading

Create a Lua file under:

```text
autorun/emurpm/adapters/
```

For example:

```text
autorun/emurpm/adapters/exampleemu.lua
```

The core enumerates Lua files in this directory, loads each file, executes it, and passes a returned table with an `id` field through `emurpm.registerAdapter()` validation. A load error, execution error, or invalid adapter interface is logged. Return the adapter table from the file; the loader performs registration, so adapter code should not register itself a second time.

The adapter file should return its adapter table:

```lua
return adapter
```

Do not rely on filename order for precedence. The core sorts registered adapters by ascending `priority`, then by adapter name.

## 3. Required adapter interface

The current core requires four functions:

| Function | Purpose |
|---|---|
| `match(procKey, is64, modSet)` | Decide whether the attached process belongs to this adapter |
| `start()` | Start adapter monitoring and initial discovery |
| `stop()` | Stop timers and release adapter-owned state |
| `scanOnce(previewOnly)` | Perform one discovery pass; support preview and active mapping |

Recommended metadata:

| Field | Purpose |
|---|---|
| `id` | Required unique identifier; normalized to lower case |
| `name` | Display name; defaults to `id` |
| `version` | Adapter version shown in the About window; defaults to `1.0.0` |
| `priority` | Match order; defaults to `100`, lower values run first |

The core currently requires the four functions above but does not require a `pause()` function. Existing timer-driven adapters may implement `pause()` as an internal helper and call it when their timer should stop polling.

### Process matching

The current core calls `match` in two passes. The first call receives `procKey`, `is64`, and `nil` for `modSet`. If no adapter matches, the core enumerates modules and calls `match` again with a set of lower-case module names.

A matcher should:

- check target bitness when the emulator requires it;
- match exact executable names or carefully bounded name patterns;
- optionally inspect known module names in `modSet`;
- avoid claiming generic processes such as `QtWebEngineProcess.exe` or other shared helper processes.

### Discovery pass and preview mode

The Auto Address action calls `scanOnce(true)` to populate the configuration preview. The running adapter calls `scanOnce(false)` to apply updated regions.

A useful convention is to return the number of valid regions found, or `0` when no usable game-memory regions are available. Keep preview mode non-destructive: it should not leave stale symbols or activate a mapping unintentionally.

## 4. Region records and scan profile

The current core helper is:

```lua
emurpm.syncAdapterRegions(adapter, regionList, scanOpts, previewOnly)
```

Each entry in `regionList` is a table:

```lua
{
    base   = hostBaseAddress,
    addr   = guestVirtualStart,
    size   = regionSizeOrNil,
    note   = "Main RAM",
    enable = true
}
```

Rules enforced by the current helper:

- `base` must pass `emurpm.isValidPtr`.
- `addr` defaults to `0`.
- `size = nil` is passed through as the mapper's unlimited-range mode. A supplied size must be a positive number.
- `note` defaults to an empty string.
- `enable` defaults to `true`; set it to `false` only when a detected region should start disabled.
- The helper accepts no more than the core's hard maximum of 128 regions.

The current scan-profile keys are:

| Key | Meaning in the core |
|---|---|
| `type3B` | Enables the 3-byte value type |
| `be2` | Enables the 2-byte big-endian value type |
| `be3` | Enables the 3-byte big-endian value type |
| `be4` | Enables the 4-byte big-endian value type |
| `floatBE` | Enables Float Big Endian |
| `doubleBE` | Enables Double Big Endian |
| `noFastScan` | Requests Fast Scan to be disabled for this profile |
| `ptrMode` | Supplies the adapter pointer mode; the current core accepts values from `0` through `3` |

Use the profile from the closest existing adapter as a starting point. Do not guess a pointer mode or enable value types without considering the target console's pointer representation and byte order.

## 5. Minimal adapter skeleton

This is a structural example, not a drop-in emulator implementation. Replace `findHostBase()` with a real, validated discovery method and use the target emulator's actual Guest address layout.

```lua
if not emurpm then return nil end

local adapter = {
    id       = "exampleemu",
    name     = "Example Emulator",
    version  = "0.1.0",
    priority = 100
}

local state = {
    timer = nil,
    lastPid = 0
}

local function findHostBase()
    -- Implement emulator-specific discovery here.
    return nil
end

function adapter.match(procKey, is64, modSet)
    if not is64 then return false end
    return procKey == "exampleemu.exe"
end

function adapter.scanOnce(previewOnly)
    local hostBase = findHostBase()
    if not emurpm.isValidPtr(hostBase) then
        return 0
    end

    local regions = {
        {
            base   = hostBase,
            addr   = 0x00000000, -- Replace with the real Guest start
            size   = 0x00100000, -- Replace with the validated region size
            note   = "Example Main RAM",
            enable = true
        }
    }

    return emurpm.syncAdapterRegions(
        adapter,
        regions,
        { ptrMode = 0 },
        previewOnly == true
    )
end

function adapter.start()
    if getOpenedProcessID() == 0 then return end

    state.lastPid = getOpenedProcessID()
    adapter.scanOnce(false)

    state.timer = createTimer(getMainForm())
    state.timer.Interval = 1500
    state.timer.OnTimer = function()
        if emurpm.activeAdapter ~= adapter then
            if state.timer then state.timer.Enabled = false end
            return
        end
        pcall(adapter.scanOnce, false)
    end
end

function adapter.stop()
    if state.timer then
        pcall(function()
            state.timer.Enabled = false
            state.timer.destroy()
        end)
        state.timer = nil
    end
    state.lastPid = 0
    -- Clear adapter-owned caches and unregister every symbol created by this adapter.
end

return adapter
```

## 6. Memory access and symbol hygiene

The core exposes helpers used by built-in adapters:

- `emurpm.isValidPtr(...)` for basic Host pointer-range validation.
- `emurpm.withNativeMemory(function() ... end)` when adapter discovery must read the emulator's native Host memory while the mapping layer is active. The helper must be called on the Cheat Engine main thread; it provides a thread-scoped native-memory bypass and is not a general synchronization primitive.
- `emurpm.regSym(name, address)` for registering or removing a symbol based on whether the address is valid.
- `emurpm.T(...)` and `emurpm.TF(...)` for localized log messages.

Treat every address read from an emulator structure as untrusted until validated. Check arithmetic overflow, alignment, region size, expected memory protections, and structural relationships before publishing a mapping. Do not infer a valid region from a single plausible pointer.

Use adapter-specific symbol prefixes, maintain a complete symbol list, and unregister all owned symbols on game close and adapter stop. Do not remove symbols owned by Cheat Engine, another adapter, or another script.

## 7. Game lifecycle and cleanup

A timer-driven adapter should periodically revalidate the process and game-memory signature. It must handle:

- CE attaching before a game has loaded;
- game launch after the emulator process is attached;
- returning to a menu or closing a game;
- loading a different game in the same emulator process;
- emulator process exit or CE process switching;
- Host memory arenas being relocated or reallocated.

When a game closes, clear adapter-owned symbols and caches, then call:

```lua
emurpm.onAdapterGameClosed(adapter)
```

Do not keep using the previous game's Host addresses. When `stop()` is called, destroy timers and release all adapter-owned resources.

## 8. Testing checklist

Before submitting an adapter, test at least:

- exact emulator name and build number;
- expected target bitness;
- initial attach with a game already running;
- attach first, then launch a game;
- close a game and launch another one;
- repeated region discovery and Host address relocation;
- preview mode versus Apply mode;
- invalid pointers, missing regions, and unexpected game states;
- CE process switching and adapter stop;
- symbols are removed when stale.

Record the emulator build, Cheat Engine version/bitness, game or test title, Windows version, and relevant EmuRPM log messages in the pull request.

## 9. Current source references

- [Adapter registration and core helpers](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/core/mapper.lua)
- [Eden adapter implementation](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/autorun/emurpm/adapters/eden.lua)
- [Update manifest](https://github.com/qiuyang1008/Cheat-Engine-Emulator-Memory-Plugin/blob/v3.0.0/manifest.txt)

Related: [Architecture Overview](Architecture-Overview) · [Language Pack Development](Language-Pack-Development) · [Contributing Guide](Contributing-Guide)
