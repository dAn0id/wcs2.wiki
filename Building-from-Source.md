# Building from Source

For developers compiling **WCS2** from source for **Linux x64** CS2 dedicated servers.

---

## Prerequisites

- **[.NET 10.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)** (`dotnet --version` -> `10.0.x`)

---

## Compile & Publish (Linux x64)

```bash
# Restore & build Release
dotnet build -c Release src/WCS2.sln

# Publish ready-to-deploy Linux x64 plugin bundle
dotnet publish src/WCS2/WCS2.csproj -c Release -r linux-x64 --no-self-contained -o publish/WCS2
```

> **Why `-r linux-x64 --no-self-contained`?**
> Publishing with `-r linux-x64 --no-self-contained` ensures `Microsoft.Data.Sqlite` bundles the Linux x64 native `libe_sqlite3.so` binary alongside `WCS2.dll`, `Dapper.dll`, `SQLitePCLRaw.*.dll`, and the default config templates under `defaults/configs/` — while keeping `CounterStrikeSharp.API` and `CS2MenuManager` runtime-excluded so they resolve from CounterStrikeSharp's `api/` and `shared/` folders.

---

## Project Structure

- `src/WCS2/Config/` — Strongly typed JSON config models (`wcs.json`, `gamedata.json`, `items.json`, `races/*.json`)
- `src/WCS2/Core/` — Sessions, player state management, progression/XP/bank, shop, bots, race registry
- `src/WCS2/Data/` — Async WAL-mode SQLite repository
- `src/WCS2/Services/` — Combat/damage hooks, weapons/restrictions, visual/audio effects, ELF64 symbol resolver, Source 2 collision tracer & teleportation, GitHub release updater
- `src/WCS2/Skills/` — Skill execution engine, composable `Primitives/`, and `CustomHandlers/`
- `src/WCS2/Menus/` — `CS2MenuManager` menu flows
- `src/WCS2/configs/` — Default server config, gamedata, 4 shop items, 12 standard race definitions, and the offline HTML / legacy CLI race builders
