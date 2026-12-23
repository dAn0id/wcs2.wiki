# Building from Source

For developers compiling **WCS2** from source for **Linux x64** CS2 dedicated servers.

---

## Prerequisites

- **[.NET 10.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)** (`dotnet --version` -> `10.0.x`)

---

The plugin and Workshop assets ship separately. For a server-only build use the [published Workshop item](https://steamcommunity.com/sharedfiles/filedetails/?id=3861001356). You can add custom races using existing icons without rebuilding the add-on.

For Workshop development, [hud/build.ps1](https://github.com/dAn0id/wcs2/blob/main/hud/build.ps1) compiles Panorama resources on Windows with CS2 Workshop Tools. Preserve the compiled `particles/wcs2/` assets alongside `panorama/` when packaging the complete add-on. Particle sources live in [hud/particles/wcs2](https://github.com/dAn0id/wcs2/tree/main/hud/particles/wcs2). See [effect checks](Skill-Effects#two-player-test).

If modifying the SSH installer, run `python3 test_setup.py` from the repository root on Linux. The tests include a virtual terminal and temporary server directories.

## Compile & Publish (Linux x64)

```bash
# Restore & build Release
dotnet build -c Release src/WCS2.sln

# Run unit & strict config validation tests
dotnet test -c Release src/WCS2.sln --no-build

# Publish ready-to-deploy Linux x64 plugin bundle
dotnet publish src/WCS2/WCS2.csproj -c Release -r linux-x64 --no-self-contained -o publish/WCS2
```

> **Why `-r linux-x64 --no-self-contained`?**
> Publishing with `-r linux-x64 --no-self-contained` ensures `Microsoft.Data.Sqlite` bundles the Linux x64 native `libe_sqlite3.so` binary alongside `WCS2.dll`, `Dapper.dll`, `SQLitePCLRaw.*.dll`, and the default config templates under `defaults/configs/` — while keeping `CounterStrikeSharp.API` and `CS2MenuManager` runtime-excluded so they resolve from CounterStrikeSharp's `api/` and `shared/` folders.

---

## Project Structure

- `src/WCS2/Config/` — Strongly typed JSON config models (`wcs.json`, `gamedata.json`, `items.json`, `races/*.json`)
- `src/WCS2/Core/` — Sessions, player state management, progression/XP/bank, shop/rebuy, race balance stats, bots, race registry & dry-run config validation
- `src/WCS2/Data/` — Async WAL-mode SQLite repository with coalescing bounded write queue
- `src/WCS2/Services/` — Combat/damage hooks, weapons/restrictions, visual/audio effects, ELF64 symbol resolver, Source 2 collision tracer & teleportation, GitHub release updater
- `src/WCS2/Skills/` — Skill execution engine, composable `Primitives/`, and `CustomHandlers/`
- `src/WCS2/Hud/` - Live skill bar, notifications and Panorama menu rendering
- `src/WCS2/Menus/` — Administration, player menus and classic fallback
- `src/WCS2/configs/` — Default server config, gamedata, 18 shop items, 20 standard race definitions, and the offline HTML race editor (`wcs2-race-builder.html`)
- `tests/WCS2.Tests/` — xUnit test suite covering core/config/persistence behavior, hardening, and strict config/race-builder validation
