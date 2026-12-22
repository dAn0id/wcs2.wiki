# Welcome to the WCS2 Wiki

WCS2 began as a port of [ThaPwned's Warcraft:Source](https://github.com/ThaPwned/WCS). It is now developed independently for CS2 Linux x64 servers on CounterStrikeSharp.

- **[Install over SSH (recommended)](SSH-Setup)**
- [Manual installation and commands](https://github.com/dAn0id/wcs2/blob/main/MANUAL.md)
- [Upgrade an existing server](Upgrading-to-3.0)

Use this wiki to create custom races, look up all built-in skill primitives and custom handlers, or compile `WCS2` from source.

## Guides & Reference

- **[Upgrade to 3.0](Upgrading-to-3.0)**
- **[Panorama HUD and Menus](Panorama-HUD-and-Menus)**

- **[Standard Races (20 Races, 83 Skills)](Races)** — Full overview and individual reference pages for all **20 bundled races** with every skill, trigger, cooldown, and level-scaled value (`v3.0.0`).
- **[Shop Items (18 Items)](Shop-Items)** — Complete reference of all **18 shop items** with costs, durations, buy modes, limits, effects, and `!shop` / `!shopinfo` / `!rebuy` / `!gift` shortcuts (`v3.0.0`).
- **[Creating Custom Races](Creating-Custom-Races)** — How to build and hot-reload custom races using the offline HTML Race Editor (`wcs2-race-builder.html`) or hand-written JSONC files, including a complete copy-paste example, triggers, targets, level scaling, and message placeholders.
- **[Skill Primitives Reference](Skill-Primitives-Reference)** — Complete parameter reference for all **64 built-in skill primitives** across Health/Defense, Combat/Economy, Control/Teleport/Respawn, and Weapons/FX.
- **[Custom Handlers Reference](Custom-Handlers-Reference)** — Reference for all **6 reusable multi-state custom handlers** (`archmage_lift_off`, `blood_mage_phoenix`, `shadow_hunter_ward`, `warden_restoration`, `succubus_skulls`, `defiladed_destructor`).
- **[Configuration Guide](Configuration-Guide)** — Complete key-by-key reference for `configs/wcs.json`, `configs/items.json`, `configs/gamedata.json`, `CS2MenuManager/config.toml`, and admin permission tiers.
- **[Troubleshooting Native Tracing](Troubleshooting-Native-Tracing)** — How ELF64 symbol resolution behaves across CS2 updates, running `wcs_tracetest`, using the `use_native_trace` kill-switch, and overriding `configs/gamedata.json`.
- **[Building from Source](Building-from-Source)** — Prerequisites, Linux x64 compile/publish commands, and C# project structure.

## Quick Links

- [Installation & Server Setup (README)](https://github.com/dAn0id/wcs2#setup)
- [Latest GitHub Releases](https://github.com/dAn0id/wcs2/releases)
- [Full Changelog](https://github.com/dAn0id/wcs2/blob/main/CHANGELOG.md)
