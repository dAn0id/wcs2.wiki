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

## 2. Automatic Self-Test & Verifying After a CS2 Dedicated Server Update

With `use_native_trace` enabled, verification uses living T or CT players or bots. Empty servers wait for a spawn. The plugin checks alternative positions and retries before switching to Dash-Teleport. A switch after failed checks or a configuration reload triggers a server-wide chat notice. Individual retries stay silent. For `wcs_tracetest`, make sure a player or bot is alive on a playing team.

You can also manually verify after updating CS2 by running **`wcs_tracetest`** in the server console / RCON (or as a Root Admin):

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
   - **Admin fix:** Immediately set `"use_native_trace": false` in `configs/wcs.json` + `wcs_reload`, then update `WCS2` via **`!wcsadmin` -> `WCS2 Updates`**, **`wcs_update`** (console / RCON / Root Admin), or [GitHub Releases](https://github.com/dAn0id/wcs2/releases) once a compatible release is published.

---

## 6. How to Find Updated Symbols Yourself

If a CS2 update breaks symbol resolution and you want to update `configs/gamedata.json` yourself (no recompiling required):

### Option A: Quick String Check (`dynamic` section)

If Valve only renamed the VProf string or RTTI class name, check `libserver.so` directly on your Linux server:

```bash
strings game/csgo/bin/linuxsteamrt64/libserver.so | grep -i "TraceShape"
strings game/csgo/bin/linuxsteamrt64/libserver.so | grep -E "CTraceFilter$"
```

Update `trace_shape_vprof_string` or `trace_filter_rtti_name` under `"dynamic"` in `configs/gamedata.json`, then run `wcs_reload` and `wcs_tracetest`.

### Option B: Community Linux Signatures (`linux_signatures` section)

Open-source CS2 projects such as **CS2Fixes** (`gamedata/cs2fixes.games.txt`) and **CounterStrikeSharp** (`gamedata/gamedata.json`) usually publish updated Linux x64 signatures for `TraceShape`, `GameTraceManager`, and `CTraceFilter` shortly after CS2 updates. Copy the hex pattern (using `?` as wildcards for variable offset bytes) into `"linux_signatures"` in `configs/gamedata.json`.

### Option C: Extract Patterns from `libserver.so` (Ghidra / IDA Free)

Open `game/csgo/bin/linuxsteamrt64/libserver.so` in **Ghidra** or **IDA**:

1. **`trace_shape`:** Search for the string `"Physics/TraceShape (Server)"` -> follow the xref to the enclosing function -> copy the first ~20–25 bytes of the function prologue and replace all 4-byte RIP-relative displacements with `? ? ? ?`.
2. **`game_trace_manager`:** Open any caller (xref) of `TraceShape` -> right before the `CALL`, locate the `MOV RDI, [RIP + disp32]` (`48 8B 3D ? ? ? ?`) or `LEA RAX, [RIP + disp32]` (`48 8D 05 ? ? ? ?`) loading the global pointer -> put it into `"pattern"` with `"rip_offset": 3, "instr_size": 7`.
3. **`trace_filter_vtable`:** Search for `"12CTraceFilter"` -> follow xref to the Itanium typeinfo -> follow xref to the vtable in `.data.rel.ro` -> pick a `LEA` instruction referencing that vtable and add it as `"pattern"` with `"rip_offset": 3, "instr_size": 7`.

Finally, run **`wcs_reload`** and **`wcs_tracetest`** to verify live. While you investigate, the automatic **Dash-Teleport fallback** keeps teleport skills playable and crash-safe.

