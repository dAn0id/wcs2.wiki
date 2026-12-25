# Creating Custom Races

Server administrators can create new races (or edit existing ones) purely in JSON without writing C# or recompiling — either with the bundled **Visual HTML Race Editor** (`wcs2-race-builder.html`) or by editing JSON/JSONC files directly.

---

## Player model

Choose **Player model** in the wizard or editor. WCS2 selects the red T or blue CT variant automatically. For a custom race, choose **Default CS2 agent** to keep the usual agent. See [model paths and inheritance](Player-Models#enable-or-disable-models) before overriding an existing race.

## Skill icons and cooldowns

[View the skill allocation menu](Screenshots#player-menus) · [Test particle effects](Skill-Effects) · [Use the Human Rift preset](Human-Alliance#human-rift)

Expand **Skill Icon** on a skill card. Automatic selects the built-in artwork or derives an icon from the first action and trigger. A manual selection writes an optional field such as `"icon": "flame"` on the skill, alongside `key` and `trigger`. The same icon appears in the skill bar and point allocation menu. Choose Automatic to remove the override. Invalid keys fall back to automatic artwork.

All 37 images are bundled with the editor and [Workshop add-on](https://steamcommunity.com/sharedfiles/filedetails/?id=3861001356). Use `PlayerAbility` or `PlayerUltimate` with per-level `cooldowns` in seconds. Keep skill keys unique. Five or six skills fit on one bar. Larger lists cycle every six seconds. Test a race with `!skillpreview race_key` after validation and reload.

## Visual HTML Race Editor (`wcs2-race-builder.html`)

`WCS2` ships a zero-dependency, single-file offline HTML race editor directly inside `configs/races/wcs2-race-builder.html` (open it locally via `file://` in any modern browser — no web server or internet connection required):

- **Automatic Required & Optional Parameters + Presets:** Selecting any of the **72 built-in primitives** or **6 custom handlers** automatically displays its `REQUIRED` and `OPTIONAL` parameters with typed inputs (dropdowns, toggles, color pickers, CS2 weapon chips), a 1-click **`Apply Recommended Skill Preset`** button, a `Start -> End` linear interpolation helper, and individual per-level inputs.
- **1-Click Random Race Generator:** Click **`Generate Random Race`** to instantly create a complete, balanced, schema-valid 4-skill race (Spawn Passive, Attacker Proc, Defensive/Death, Ultimate) ready to tweak or export, or randomize individual skills with **`Randomize Skill`** / **`+ Add Random Skill`**.
- **Interactive Mouseover Tooltips:** Hovering over any primitive, custom handler, trigger, target, or parameter displays a floating tooltip explaining its behavior, type, default value, and when to use it.
- **JSONC Import & Live Preview:** Drag-and-drop or import any existing `.json` / `.jsonc` race (comments and trailing commas are stripped automatically), inspect the live syntax-highlighted JSON preview with real-time schema validation, copy or download `<race_key>.json` into `configs/races/`, and run `wcs_reload` to activate live without restarting.

---

### Build a race with the wizard

Open the offline HTML file and follow the four steps. Start with a preset, configure the skills and add a fifth skill if needed. Review the validation messages before exporting. Switch to the advanced editor for individual actions and custom parameters.

Use `damage_type` in the action parameters to match skill damage to a resistance. For example, use `fire` for fire damage and `ice` for frost. Check the armor override on the action when testing against armored targets. The strongest matching resistance applies.

To give a spawn skill a visual cue, add this action to its `actions` array in the advanced editor.

```json
{"type":"skill_fx","target":"self","params":{"effect":"phoenix"}}
```

This plays the effect without granting a revive. Use [the effect catalog](Skill-Effects#effect-catalog) for other names. For a landing attack, see [Belly Stomp](Fat-Guy) and its [ground_slam configuration](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/fat_guy.json).

## 1. Where to Add Custom Races & Hot-Reload

1. Create a new JSON file under `game/csgo/addons/counterstrikesharp/plugins/WCS2/configs/races/<race_key>.json` (for example `frost_assassin.json`).
   - Your custom `.json` files in `configs/races/` are **never overwritten** when updating `WCS2` (releases ship templates under `defaults/configs/` and only seed missing `.json` files).
   - Standard JSON plus **`//` line comments**, `/* ... */` block comments, and **trailing commas** (JSONC) are supported.
2. Run **`wcs_reload validate`** first to dry-run your edits in a disposable registry (reports skipped/malformed files, unknown primitives/handlers, and clamped values with exact file/field paths without touching live state), then run **`wcs_reload`** in the server console (or via RCON / admin console) to load your new race live without restarting the server.
   - Check the server log for `[WCS2] Loaded <N> races across <M> categories.` to confirm your file parsed cleanly.

---

## 2. Copy-Paste Example Race

Save as `plugins/WCS2/configs/races/frost_assassin.json`:

```jsonc
{
  "key": "frost_assassin",
  "enabled": true,          // Optional (default true); set false to disable a race without deleting its file
  "name": "Frost Assassin",
  "author": "ServerAdmin",
  "description": "Fast, stealthy striker with frost slows and an electric dash.",
  "required_level": 0,      // Total player level required to pick this race (0 = unlocked)
  "max_level": 0,           // Max race level (0 = uncapped)
  "team_limit": 0,          // Max players per team on this race (0 = unlimited)
  "restrict_team": 0,       // 0 = both teams, 2 = T only, 3 = CT only
  "categories": ["Custom races", "All races"],
  "allowed_weapons": [],    // Optional allowlist, e.g. ["weapon_knife", "weapon_p250", "weapon_c4"]
  "restricted_weapons": [], // Optional denylist when allowed_weapons is empty, e.g. ["weapon_awp"]

  // Optional race-level lifecycle actions (also supports death_actions, round_start_actions, round_end_actions)
  "spawn_actions": [
    {
      "type": "beam_ring",
      "target": "self",
      "params": { "radius": 70, "r": 120, "g": 220, "b": 255, "width": 5, "duration": 1.5, "z_offset": 15 }
    }
  ],

  "skills": [
    {
      "key": "frost_cloak",
      "name": "Frost Cloak",
      "description": "Grants stealth and faster movement on spawn.",
      "trigger": "PlayerSpawn",
      "max_level": 5,
      "required_level": 0,  // Race level required to invest points in this skill
      "actions": [
        {
          "type": "invisibility",
          "target": "self",
          "delay": 0.5,
          "level_values": { "alpha": [230, 205, 180, 155, 130] },
          "params": { "message": "Frost Cloak - {pct}% invisible." }
        },
        {
          "type": "speed",
          "target": "self",
          "level_values": { "value": [1.10, 1.15, 1.20, 1.25, 1.30] },
          "params": { "mode": "set", "source": "frost_cloak" }
        }
      ]
    },
    {
      "key": "chilling_blade",
      "name": "Chilling Blade",
      "description": "Chance on hit to slow your target and deal bonus damage.",
      "trigger": "PlayerAttacker",
      "max_level": 5,
      "required_level": 0,
      "chances": [10, 14, 18, 22, 26], // Proc chance % per skill level (empty = 100%)
      "weapons": [],                   // Optional weapon filter, e.g. ["weapon_knife"] or ["weapon_hegrenade"]
      "actions": [
        {
          "type": "speed",
          "target": "victim",
          "level_values": {
            "value": [0.85, 0.80, 0.75, 0.70, 0.65],
            "duration": [1.0, 1.3, 1.6, 1.9, 2.2]
          },
          "params": {
            "mode": "set",
            "source": "chilling_blade",
            "prevent_stack_key": "is_slowed",
            "message": "Slowed {victim} for {duration}s!",
            "victim_message": "{attacker} slowed you for {duration}s!"
          }
        },
        {
          "type": "bonus_damage",
          "target": "victim",
          "level_values": { "min_damage": [4, 6, 8, 10, 12], "max_damage": [8, 10, 12, 15, 18] },
          "params": { "center_message": "Chilling Blade +{damage} damage!" }
        }
      ]
    },
    {
      "key": "frost_dash",
      "name": "Frost Dash",
      "description": "Launch yourself forward where you aim.",
      "trigger": "PlayerUltimate",
      "max_level": 5,
      "required_level": 5,
      "cooldowns": [8.0, 7.0, 6.0, 5.0, 4.0], // Cooldown in seconds per skill level
      "actions": [
        {
          "type": "teleport_dash",
          "target": "self",
          "level_values": { "force": [800, 950, 1100, 1250, 1400] },
          "params": {
            "z_boost": 150,
            "sound": "UIPanorama.equip_musicKit",
            "sound_volume": 0.5,
            "particle_count": 2
          }
        }
      ]
    }
  ]
}
```

---

## 3. Triggers, Targets, Scaling & Placeholders

### How `level_values` vs `params` Work

- **`level_values`**: Dictionary of numeric arrays indexed by skill level (index `0` = level 1, index `1` = level 2, ..., clamped to the last element if the array is shorter than `max_level`). Example: `"level_values": { "amount": [10, 20, 30] }`.
- **`params`**: Static constants (numbers, strings, booleans, `[r, g, b]` color arrays, or string arrays). Any numeric key accepted in `level_values` can also be set as a constant in `params`.
- **`delay`**: Optional delay in seconds before an action executes (automatically cancelled if the round ends or the player disconnects).
- **Automatic cooldown refund:** If a primary action fails to activate (e.g. teleport blocked, target already frozen, insufficient cash, no dead teammates, or all enemies immune), trailing actions in the same skill are skipped and the ultimate/ability cooldown is refunded.

### Valid `trigger` Values

Enum names in `SkillTrigger` (case-insensitive):

| Trigger | Fires When |
| --- | --- |
| `PlayerSpawn` | Player spawns alive (race `spawn_actions` run first, then `PlayerSpawn` skills) |
| `PlayerAttacker` | Player deals non-skill weapon/grenade damage to an enemy |
| `PlayerVictim` | Player takes damage from an enemy (before damage resolves) |
| `PlayerDeath` | Player dies |
| `PlayerKill` | Player kills an enemy |
| `PlayerUltimate` | Player activates `ultimate` / `css_ultimate` (or inspect bind) |
| `PlayerAbility` | Player activates `ability` / `css_ability` |
| `PlayerRoundStart` | Round starts (race `round_start_actions` / matching skills) |
| `PlayerRoundEnd` | Round ends (race `round_end_actions` / matching skills) |
| `PlayerBuy` | Shop item instant purchase (`items.json`) |

### Valid `target` Selectors

- **Single-target:** `"self"` (or `"owner"`), `"victim"`, `"attacker"`, `"enemy"` (resolves to the opposite player in combat, or nearby enemies in `aura`).
- **Team / AoE:** `"team"` (alive teammates within `radius`, plus self when `include_self` is `true`, for `aura`), `"nearby_enemies"` (for `aoe_damage`, `aoe_freeze`), `"nearby_teammates"` (alive teammates within `radius`, excluding self), `"all_teammates"` (all alive teammates, excluding self).
- **Audio (`sound`):** `"self"`, `"victim"`, `"attacker"`, or `"all"` (every connected human player).

### Message Placeholders

Usable in `message`, `center_message`, `attacker_message`, `victim_message`, `target_message`, `text`, etc.:

`{value}`, `{pct}`, `{amount}`, `{damage}`, `{heal}`, `{duration}`, `{chance}`, `{count}`, `{owner}`, `{attacker}`, `{victim}`

---

## Next Steps

- Browse all 72 built-in actions in **[Skill Primitives Reference](Skill-Primitives-Reference)**.
- See bespoke multi-state skills in **[Custom Handlers Reference](Custom-Handlers-Reference)**.
