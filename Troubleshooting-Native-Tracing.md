# Troubleshooting Native Tracing & CS2 Updates

`WCS2` uses a self-contained native Source 2 collision tracer (`ElfSymbolResolver` + `Source2TraceEngine`) on Linux x64 to prevent teleporting or spawning props inside walls, floors, ceilings, clips, or solid props.

This page explains how it behaves across CS2 updates, how to verify it is healthy, and how to immediately recover if a major CS2 engine update ever breaks it.

---

## 1. How Dynamic ELF64 Resolution Works

Instead of relying solely on fragile byte signatures that break on routine CS2 compiler patches, `WCS2` resolves all three required symbols directly from `libserver.so` ELF64 metadata on disk (`"resolution_mode": "auto"` in `configs/gamedata.json`):

1. **`CTraceFilter` vtable** — via Itanium C++ RTTI (`"12CTraceFilter"` -> typeinfo -> `.data.rel.ro` vtable)
2. **`CGameTraceManager::TraceShape`** — via VProf string xref (`"Physics/TraceShape (Server)"`) + `.eh_frame_hdr` unwind info / prologue scan
3. **`g_pGameTraceManager`** — via caller consensus across all `TraceShape` call sites in `.text`

If any symbol cannot be resolved dynamically, `"auto"` falls back to `linux_signatures` in `configs/gamedata.json`. If neither succeeds, native tracing disables itself cleanly (`IsAvailable = false`) and `TeleportService` automatically falls back to a **physics-based Dash-Teleport** (velocity launch along aim direction) — 100% crash-safe and wall-safe with zero native calls.

---

## 2. Verifying After a CS2 Dedicated Server Update

After updating CS2, run **`wcs_tracetest`** in the server console / RCON (or as a WCS admin):

```text
wcs_tracetest
```

Also check your startup log for:

```text
[WCS2] Source2TraceEngine initialized cleanly (mode=auto): TraceShape=[dynamic-elf] ..., GTM*=[dynamic-elf] ..., FilterVtable=[dynamic-elf] ...
```

**Healthy signs:**
- All three symbols resolve via `[dynamic-elf]` (or `[gamedata]` if overridden).
- `wcs_tracetest` completes cleanly with plausible finite line + hull hit results and zero crashes.

---

## 3. Emergency Kill-Switch (Immediate Fix Without Updating `WCS2`)

If a major CS2 update causes teleport crashes, segfaults, or broken traces:

1. Open `game/csgo/addons/counterstrikesharp/plugins/WCS2/configs/wcs.json`.
2. Set:
   ```json
   "use_native_trace": false
   ```
3. Run **`wcs_reload`** in the server console / RCON (or restart the server).

Setting `"use_native_trace": false` completely disables all native calls to `libserver.so` and switches teleportation to the crash-safe, wall-safe **Dash-Teleport fallback** until a `WCS2` update is released.

---

## 4. Using `configs/gamedata.json` Overrides

`configs/gamedata.json` supports three resolution modes:

| `resolution_mode` | Behavior |
| --- | --- |
| `"auto"` *(default)* | Dynamic ELF64 resolution first, falling back per-symbol to `linux_signatures` in `gamedata.json`. |
| `"dynamic"` | Dynamic ELF64 resolution only (ignores `linux_signatures`). |
| `"gamedata"` | Uses only `linux_signatures` from `gamedata.json` (manual admin override without recompiling). |

After editing `configs/gamedata.json`, run **`wcs_reload`** and **`wcs_tracetest`** to apply and verify live.

---

## 5. Symbol Resolution vs. Struct/ABI Changes

It helps to distinguish two different kinds of CS2 update breakages:

1. **Symbol resolution fails (safe, no crash):**
   - Example: Valve renames the VProf string `"Physics/TraceShape (Server)"` or changes how `TraceShape` is inlined.
   - `WCS2` logs which symbol failed, tries `gamedata.json`, and safely falls back to managed teleportation if unresolved.
   - **Admin fix:** Update `linux_signatures` in `configs/gamedata.json` (with `"resolution_mode": "auto"` or `"gamedata"`), or wait for a `WCS2` release.
2. **C++ struct layout or function ABI changes (requires a `WCS2` release):**
   - Example: A major CS2 physics/subtick update shifts field offsets inside `CGameTrace`, `CTraceFilter`, `Ray_t`, or changes `MaskPlayerSolid` (`0x1C300B`) or the `TraceShape` signature.
   - Dynamic ELF64 resolution may still find all three addresses, but calling `TraceShape` with outdated struct offsets can return invalid values (caught by `float.IsFinite` checks) or cause a crash on trace.
   - **Admin fix:** Immediately set `"use_native_trace": false` in `configs/wcs.json` + `wcs_reload`, then update `WCS2` via **`!wcsadmin` -> `[ROOT] WCS2 Updates`** (or [GitHub Releases](https://github.com/dAn0id/wcs2/releases)) once a compatible release is published.
