# Configuration Guide

All `WCS2` configuration files live under `game/csgo/addons/counterstrikesharp/plugins/WCS2/configs/` and support **JSONC** (`//` line comments, `/* ... */` block comments, and trailing commas).

The bundled `wcs.json` now includes short English comments for every setting. WCS2 adds missing descriptions on upgrade and with `wcs_sync_defaults patch`. Existing inline notes take priority. Compact lines with several settings are left intact when a comment would hide another value.

WCS Admin edits only the selected setting and preserves comments and custom keys.

**Audio settings** in `!wcsadmin` control `ultimate_ready_sound` and `skill_sounds` (both on by default) and `skill_sound_volume` (100%). Players can mute either category in `!settings` or choose a personal volume. Server switches take priority.

- **Root admins:** Open **WCS2 Updates** to check GitHub. Panorama refreshes the status automatically. **Compare Default Configs** lists differences. Confirm a single file to install it or replace local edits, or select **Cancel** to return. These actions require root permissions.

- **Safe Updates & Patching:** Starting with 3.0.4, the first plugin load after a version change adds missing top-level keys to `configs/wcs.json`. Existing values and comments remain intact. WCS2 records the last successfully checked version in `configs/.wcs-config-version`. If a check fails it is retried at the next plugin load. Ordinary restarts of the same version skip successful checks. Root Admins and server console / RCON can install or update shipped default races and `items.json` on demand via `!wcsadmin` -> **`Compare Default Configs`** or **`wcs_sync_defaults [list|patch|all|<file>]`**. Running **`wcs_sync_defaults patch`** safely appends missing top-level default keys into `configs/wcs.json` while preserving comments, formatting, and existing values (backing up to `wcs.json.bak` first with automatic rollback on validation failure). `SaveConfig` also writes an atomic `wcs.json.bak` snapshot before overwriting a valid `wcs.json`.
- **Live Reload & Dry-Run Validation:** Run **`wcs_reload validate`** first to dry-run `wcs.json`, `gamedata.json`, `items.json`, and `races/*.json` in a disposable registry — reporting skipped/malformed files, unknown primitives/handlers, and clamped values with exact file/field paths without mutating live state or player sessions. Apply changes live without restarting via **`wcs_reload`** in the server console / RCON (or as a WCS Admin). If a file contains a JSON syntax error during `wcs_reload`, `WCS2` logs the error and keeps the previous valid config active.

---

## 1. `configs/wcs.json` — Main Plugin Configuration

### Community server listing

Players can find public WCS2 servers on [wcs2.org](https://wcs2.org/). **Telemetry is on by default.** Keep the following setting in `configs/wcs.json` to participate. Password-protected servers are excluded from the public list.

```json
"telemetry_enabled": true
```

Set the value to `false` to opt out of both public listing and statistics reporting. After changing the setting, run `wcs_reload` in the server console or restart CS2.

**If your server is missing**, check that it is public and run `wcs_telemetry_status`. Look for `enabled=true`, the last report time and any HTTP error. With telemetry enabled, `wcs_telemetry_report` requests a report without waiting for the next five-minute interval. A successful report does not guarantee an immediate website refresh.

Reports use a stable server key. The public listing can show the server name, address, game port, map and player count. See [what WCS2 reports](https://github.com/dAn0id/wcs2/blob/main/MANUAL.md#public-community-server-listing-and-statistics).

The old nested switch migrates automatically. The plugin manages routing, the 300-second interval, `telemetry_key.pkcs8` and the endpoint `https://wcs2stats.tactical-waiting.com/api/v1/report`.

### Core & Identity

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `telemetry_enabled` | `bool` | `true` | Enable [public listing on wcs2.org](#community-server-listing) and send server statistics every five minutes. |
| `default_race` | `string` | `"undead_scourge"` | Race key assigned to brand-new players (and fallback if a player's saved race was removed). |
| `database_file` | `string` | `"wcs2.sqlite"` | SQLite database filename created inside `plugins/WCS2/data/`. Uses WAL mode (`synchronous=NORMAL`, `busy_timeout=5000`). |
| `database_backup_keep` | `int` | `5` | Number of `wcs_db_backup` snapshots retained next to the database (`>= 1`; oldest matching backups are pruned first). |
| `chat_prefix` | `string` | `"[WCS]"` | Prefix printed before chat notifications. |
| `server_tag` | `string` | `"wcs2"` | Enables automatic server discovery tagging in `sv_tags` on load, map start, and `wcs_reload`. When non-empty, `WCS2` ensures both `wcs` and `wcs2` (plus any additional comma-separated tag(s) configured here) are present in `sv_tags` while preserving existing tags. Set to `""` to disable. |
| `log_level` | `string` | `"info"` | Minimum internal log level (`"debug"`, `"info"`, `"warn"`, or `"error"`). Updates live on `wcs_reload`; explicit console command output and 1-line startup/reload summaries remain visible. |

### XP & Leveling

Required XP for the next race level is `xp_interval * max(1, current_level)`.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `xp_interval` | `int` | `80` | Base XP multiplier per level (`required_xp = xp_interval * level`, minimum `10`). |
| `min_players_for_xp` | `int` | `0` | Minimum connected human players required to earn match XP (`0` = disabled; admin grants and skill/item `give_xp` bypass this gate). |
| `kill_xp` | `int` | `20` | Base XP awarded for killing a human enemy. |
| `kill_bot_xp` | `int` | `20` | Base XP awarded for killing a bot enemy. |
| `knife_xp` | `int` | `40` | Extra bonus XP for knife/bayonet kills. |
| `headshot_xp` | `int` | `15` | Extra bonus XP for headshot kills. |
| `assist_xp` | `int` | `15` | XP awarded to the kill assister (`0` to disable). |
| `bonus_xp_per_level_diff` | `int` | `4` | Extra XP per race-level difference when killing a higher-level enemy. |
| `bonus_xp_level_cap` | `int` | `40` | Maximum level difference counted for `bonus_xp_per_level_diff`. |
| `nemesis_kills` | `int` | `3` | Consecutive human-vs-human kills of the same victim (without dying to them in between) to mark the attacker as their nemesis (`<= 0` disables the feature completely). |
| `nemesis_bonus_xp` | `int` | `25` | Flat bonus XP awarded for killing your nemesis (added before the runtime XP multiplier; clamped to `[0, 1000]`). |
| `bounty_streak_threshold` | `int` | `0` | Opt-in Most-Wanted map kill-streak threshold on human enemies (`0` = disabled). |
| `bounty_xp` | `int` | `50` | Bonus XP awarded for claiming a Most-Wanted bounty (clamped to `[0, 1000]`; no event-multiplier stacking). |
| `featured_race_enabled` | `bool` | `false` | Enables deterministic weekly Featured Race rotation (ISO-8601 week), highlighted in `!changerace` and spawn summaries. |
| `featured_race_xp_factor` | `float` | `1.25` | XP multiplier applied to the weekly Featured Race (clamped to `[1.0, 2.0]`; combined cap with runtime XP events is `3.0x`). |
| `featured_race_max_required_level` | `int` | `60` | Maximum `required_level` for races eligible to be selected as the weekly Featured Race. |
| `mvp_xp` | `int` | `0` | Opt-in bonus XP awarded to the round MVP (`0` = disabled; clamped to `[0, 200]`; skipped in warmup). |
| `revive_contract_xp` | `int` | `0` | Opt-in support contract XP awarded once per round to a reviver whose revived human teammate survives to round end on the same team (`0` = disabled; clamped to `[0, 100]`; no event-multiplier stacking). |
| `prediction_xp` | `int` | `0` | Opt-in bonus XP for dead players and spectators who correctly predict the round winner via `!predict [t\|ct]` / `!twin` / `!ctwin` (`0` = disabled; clamped to `[0, 200]`; no event-multiplier stacking). |
| `daily_quest_xp` | `int` | `0` | Opt-in XP reward paid once per UTC day upon completing all 4 Daily Quest objectives via `!quest` (5 headshots, 1 plant/defuse, 5 assists, 1 knife kill; `0` = disabled; clamped to `[0, 1000]`; no event-multiplier stacking). |
| `team_diversity_bonus` | `bool` | `false` | Enables the opt-in round-end Team Race-Diversity XP bonus (based on each player's first spawn race of the round). |
| `team_diversity_bonus_xp` | `int` | `10` | Bonus XP per qualifying player when `team_diversity_bonus` triggers (clamped to `[0, 200]`; no event-multiplier stacking). |
| `team_diversity_min_races` | `int` | `4` | Minimum distinct races fielded by a team to earn `team_diversity_bonus_xp` (clamped to `[2, 10]`). |
| `round_survival_xp` | `int` | `10` | XP awarded at round end to surviving players on the losing team. |
| `round_win_xp` | `int` | `20` | XP awarded at round end to players on the winning team. |
| `comeback_xp` | `int` | `0` | Opt-in comeback XP awarded at round end to human players on a losing streak (`0` = disabled; clamped to `[0, 200]`; disabled in FFA). |
| `comeback_after_losses` | `int` | `4` | Consecutive round losses required before `comeback_xp` triggers (clamped `>= 2`). |
| `bomb_plant_xp` | `int` | `10` | XP awarded for planting C4. |
| `bomb_explode_xp` | `int` | `10` | XP awarded to the planter when C4 detonates. |
| `bomb_defuse_xp` | `int` | `20` | XP awarded for defusing C4. |
| `hostage_rescue_xp` | `int` | `10` | XP awarded for rescuing a hostage. |

### Rested XP, Level Bank & Prestige

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `rested_xp_enabled` | `bool` | `true` | Enables Rested XP accrual (bonus XP pool consumed gradually whenever XP is earned). |
| `rested_xp_gained_base` | `int` | `10` | Flat Rested XP consumed per XP event before adding the percentage portion. |
| `rested_xp_gained_percent` | `float` | `0.01` | Fraction of remaining Rested XP also consumed per XP event (`0.01` = 1%). |
| `rested_xp_online_interval_seconds` | `int` | `60` | Seconds between `+1` online Rested XP ticks while connected. |
| `rested_xp_offline_interval_seconds` | `int` | `120` | Seconds offline per `+1` Rested XP accrued between disconnects and reconnects. |
| `rested_xp_offline_max_seconds` | `int` | `604800` | Cap on offline Rested XP accrual window (`604800` = 7 days). |
| `rested_xp_pool_cap` | `int` | `5000` | Maximum Rested XP pool accrued via online/offline ticks (`0` = unlimited; existing pools already above cap are never reduced). |
| `new_player_bank_bonus` | `int` | `15` | Free levels placed into `!wcsbank` when a brand-new player connects for the first time. |
| `prestige_bank_bonus` | `int` | `10` | Levels awarded into `!wcsbank` each time a player prestiges a maxed-out race via `!prestige` (or `!wcs -> Prestige Race`). `TotalLevel` is preserved across prestiges so unlocked races are never lost. |
| `prestige_max` | `int` | `0` | Maximum Prestige tier (`★N`) allowed per race (`0` = unlimited). |
| `mastery_kill_thresholds` | `int[]` | `[100, 500, 2000]` | Cumulative human-vs-human kills per race required to unlock Bronze, Silver, and Gold Mastery tiers (shown in `!myraceinfo` / `!raceinfo`). |
| `mastery_bank_rewards` | `int[]` | `[1, 3, 5]` | One-time `!wcsbank` level rewards granted when reaching each corresponding Mastery tier. |

### Gameplay, Menus & UX

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `ffa_enabled` | `bool` | `false` | Free-For-All mode: allows skills, combat triggers, AoE, and kill XP against same-team players. |
| `changerace_next_round` | `bool` | `false` | `false` = race change applies immediately; `true` = queued until next spawn when alive. |
| `resetskills_next_round` | `bool` | `false` | `false` = `!resetskills` applies immediately; `true` = queued until next spawn when alive. |
| `race_clan_tag` | `bool` | `true` | Show the total prestige badge in the scoreboard clan field. The skill bar shows prestige for the active race. |
| `spawn_text` | `bool` | `true` | Prints a short chat hint on spawn with active race, level, and `!wcs`. |
| `spawn_text_disable_level` | `int` | `20` | Stops printing `spawn_text` once a player's Total Level reaches this value. |
| `level_up_effect` | `bool` | `true` | Plays a 3D gold level-up visual effect and `UI.XP.LevelUp` sound on level up. |
| `top_announcement_enable` | `bool` | `true` | Broadcasts a chat banner when a top-ranked player connects. |
| `top_announcement_limit` | `int` | `10` | Maximum rank that triggers the connect announcement (e.g. Top 10). |
| `unlock_race_notification` | `bool` | `true` | Notifies players in chat when leveling up unlocks a higher-tier race. |
| `default_menu_type` | `string` | `"wasd"` | Classic fallback renderer only. Values are `wasd`, `html`, `chat` and `console`. Panorama opens by default. |
| `allow_inspect_ultimate_bind` | `bool` | `true` | Allow opt-in activation with the Inspect key (default F) once per press outside menus. |
| `ultimate_ready_sound` | `bool` | `true` | Allow the personal ultimate ready chime independently of text notifications. |
| `skill_sounds` | `bool` | `true` | Allow skill effects and ability feedback sounds. Players can mute them in `!settings`. |
| `skill_sound_volume` | `int` | `100` | Default skill volume in percent. Personal choices range from 0 to 100 in steps of 10. |
| `ultimate_notifications` | `string` | `"infobox"` | Skill feedback mode (`infobox`, `chat`, `off`). Off suppresses passive alerts. Direct key presses still receive feedback. The live HUD replaces the passive text alert. The chime has a separate switch. |
| `damage_numbers_size` | `float` | `100` | Server-wide font size from 1 to 250. Choose **!wcsadmin > Admin Settings > Damage Number Size** for 28 (legacy), 50, 75, 100, 125, 150, 200 or 250. Changes apply on the next hit. Run `wcs_reload` after manual edits. |
| `custom_player_models_enabled` | `bool` | `true` | Allow [verified Workshop models](Player-Models) for all races that select one. Toggle under **!wcsadmin → Admin Settings → Custom Player Models**. |
| `damage_numbers_enabled` | `bool` | `true` | Show floating damage to the attacker. Critical damage is gold and healing numbers are green. Toggle globally in **!wcsadmin > Admin Settings > Damage Numbers**. Players can opt out under **!settings** until plugin restart. Disable standalone DmgNumbers to avoid duplicates. |
| `kill_recap_enabled` | `bool` | `true` | Enable the post-death recap. Per-player settings control visibility and duration (3, 5, 7, 10 or 15 seconds). Respawn clears the Panorama recap. Classic fallback uses center HTML. |
| `shop_gift_enabled` | `bool` | `false` | Enables opt-in shop item gifting via `!gift` (2-stage menu or `!gift <teammate> <item>` shortcut; max 1 gift per payer per round). |
| `use_native_trace` | `bool` | `true` | Enables native Source 2 `TraceShape` collision tracing for teleport/prop placement. Set to `false` (+ `wcs_reload`) as an instant kill-switch to use the physics-based Dash-Teleport fallback (`wcs_tracetest` also respects this kill-switch). See [Troubleshooting Native Tracing](Troubleshooting-Native-Tracing). |

### Bots

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `bot_random_race` | `bool` | `true` | Assigns bots a random eligible race once per round (respecting `restrict_team` and `team_limit`). |
| `bot_ability_chance` | `float` | `0.15` | Chance (`0.0`–`1.0`) every 8 seconds for an alive bot to activate its Ultimate or Ability. |
| `bot_ignore_level_requirement` | `bool` | `false` | `false` = bots only pick `required_level: 0` races; `true` = bots can pick any race regardless of `required_level`. |
| `bot_excluded_races` | `string[]` | `[]` | Case-insensitive race keys excluded from random bot race selection (e.g. VFX-heavy or complex teleport/ward races); `wcs_reload validate` warns on unknown keys. |

### Admins & In-Game GitHub Updater

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `admin_steam_ids` | `ulong[]` | `[]` | Ships empty (`[]`) by default so no SteamID is pre-authorized. Add 17-digit SteamID64 integers to grant **Root Admin** access (all `!wcsadmin` actions, `wcs_tracetest`, config sync, and in-game updates). |
| `update_check_enabled` | `bool` | `true` | Enables automatic once-per-map GitHub release checks for Root Admins on team join. |
| `github_repo` | `string` | `"dAn0id/wcs2"` | GitHub repository (`owner/repo`) queried for latest releases. |
| `github_token` | `string` | `""` | Optional read-only GitHub token. Leave empty for public repos; only needed for private forks or higher API rate limits. Startup and `wcs_reload` log a warning if `wcs.json` contains a token while group- or world-readable (`chmod 600` recommended). |

> **Updater Integrity & Security:** In-game updates (`!wcsadmin -> WCS2 Updates`, `wcs_update` / `wcs_update_install`) enforce mandatory `SHA256SUMS.txt` verification against the GitHub release (aborting if `SHA256SUMS.txt` is missing, has no matching entry, or fails checksum verification), restrict downloads to official GitHub hosts, enforce archive extraction entry/size caps, and back up existing files to `.bak` with automatic rollback on mid-install failure (`configs/` and `data/` remain untouched).

### Stock CS2 Model Paths

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `default_barrel_model` | `string` | `"models/props/containers/barrels/steel_drum_barrel_01a.vmdl"` | Stock CS2 barrel `.vmdl` precached for prop disguises and oil barrels (`defiladed_destructor`). |
| `default_t_agent_model` | `string` | `"characters/models/tm_phoenix/tm_phoenix.vmdl"` | Stock Terrorist agent `.vmdl` precached on server start. |
| `default_ct_agent_model` | `string` | `"characters/models/ctm_sas/ctm_sas.vmdl"` | Stock Counter-Terrorist agent `.vmdl` precached on server start. |

---

## 2. `configs/items.json` — Shop Items

`configs/items.json` is a JSON array of shop items shown in `!shopmenu`. Each item uses the same composable [Skill Primitives](Skill-Primitives-Reference) as races:

| Field | Type | Description |
| --- | --- | --- |
| `key` | `string` | Unique lowercase identifier (e.g. `"boots_of_speed"`). |
| `name` | `string` | Display name shown in `!shopmenu`. |
| `description` | `string` | Short description shown in `!shopinfo`. |
| `category` | `string` | Shop category label (default `"Shop"`). |
| `cost` | `int` | In-game CS2 cash price (`$0`–`$16000`). |
| `required_level` | `int` | Minimum player Total Level required to buy (`0` = unlocked). |
| `buy_mode` | `int` | `0` = `DeadOnly`, `1` = `AliveOnly`, `2` = `Both` (alive or dead). |
| `duration` | `int` | `0` = `Instant` (one-shot effect on purchase), `1` = `UntilDeath` (re-applied on spawn until the player dies), `2` = `Round` (cleared at round end). |
| `max_count` | `int` | Maximum active copies a player can hold at once (`0` = unlimited). |
| `max_per_round` | `int` | Optional per-round purchase limit per player (`0` = unlimited). Used e.g. on *Tome of Experience* and *Scroll of Respawn* (`1` per round). |
| `trigger` | `string` | `"PlayerBuy"` (instant items), `"PlayerSpawn"` (applied if alive and re-applied on spawn while owned), or combat triggers like `"PlayerAttacker"`, `"PlayerVictim"`, `"PlayerKill"`, `"PlayerDeath"`. |
| `chance` | `float` | Optional proc chance (`0–100`, default `100`) for event-driven shop items (e.g. `50` on Vampire Dagger). |
| `actions` | `array` | List of primitive actions (`type`, `target`, optional `delay`, `params`). |

### Player Convenience Commands & Personal Settings

- **`!prestige`** (or `!wcs -> Prestige Race`): Resets a maxed-out current race back to Lv. 0 for a persistent `★N` Prestige badge and `+prestige_bank_bonus` Level Bank levels while keeping `TotalLevel` intact.
- **`!spend all`** / **`!spendskills all`** (or `Spend All Evenly` in `!spendskills`): Evenly distributes all unused skill points across eligible skills (lowest-level first) in a single step. `!spendskills` also includes **`>> Refund a Skill Point`** at the bottom to refund a single invested skill point (respecting `resetskills_next_round` when alive).
- **`!bank <amount|all>`** / **`!wcsbank <amount|all>`**: Withdraws banked levels directly without opening the menu; `!bank all` (and *Withdraw All Needed* in `!wcsbank`) withdraws at most the open skill points still needed to max every skill on your current race.
- **`!changerace [name]`** / **`!cr [name]`**: Includes **Favorites** (`Manage Favorites`), **Recently Played** (last 3 races), search filtering, and `[Req N, you: M]` unlock progress on locked races.
- **`!wcstop [race]`** & **`!myinfo [race]`**: `!wcstop` shows the global Top 10 (with an automatic own-rank footer when outside Top 10) or Top 10 for a specific race (`!wcstop undead`); `!myinfo <race>` peeks your own level, XP, prestige, and skills on any race without switching.
- **`!shop [item]`**, **`!shopinfo [item]`**, **`!rebuy`** & **`!gift [player] [item]`**: `!shop` stays flat with currently buyable items sorted first and unavailable items at the bottom; `!shop <query>` quick-buys a unique matching item directly; `!shopinfo <query>` inspects one item's full details in chat; `!rebuy` (or `>> Rebuy Last Items` in `!shop`) re-purchases your last non-instant shop items, **Shop Auto-Buy** in `!shop` or `!settings` automatically rebuys on spawn, and `!gift` (when `shop_gift_enabled` is `true`) gifts a shop item to a teammate.
- **`!quest`**, **`!predict [t|ct]`** (`!twin` / `!ctwin`) & **`!wcssession`**: `!quest` displays today's Daily Multi-Objective Quest progress (paired with a 5-second round-start HTML toast when `daily_quest_xp > 0`); `!predict` / `!twin` / `!ctwin` lets dead players and spectators lock one round-winner prediction per round (when `prediction_xp > 0`); `!wcssession` shows your personal map-session kills, deaths, K/D, XP earned, and level-ups.
- **`!myraceinfo`** / **`!raceinfo [name]`**: Displays race skills along with your persistent per-race **Mastery Tier** (Bronze / Silver / Gold) and kill progress.
- **`!settings` / `!wcssettings`** saves Inspect activation, notifications, sounds, [skill volume and effect quality](Skill-Effects), recap visibility and duration, auto-buy, spawn text and spectator information. Classic style is available during fallback. Only WASD shows the confirmation key.

---

## 3. `configs/gamedata.json` — Native Trace Resolution

Controls how `Source2TraceEngine` resolves `libserver.so` symbols on Linux x64 (`"auto"`, `"dynamic"`, or `"gamedata"`). See **[Troubleshooting Native Tracing](Troubleshooting-Native-Tracing)** for full details, `wcs_tracetest` diagnostics, and how to update signatures after CS2 patches.

---

## 4. `shared/CS2MenuManager/config.toml` — Classic fallback controls

`CS2MenuManager` stores its global menu config outside the `WCS2` folder at `game/csgo/addons/counterstrikesharp/shared/CS2MenuManager/config.toml`. `WCS2` automatically reloads it on startup and on `wcs_reload`.

Key recommended settings:

```toml
[ForceConfigSettings]
ForceConfigSettings = true   # or set false to let plugins override per menu

[Buttons]
ScrollUp = "W"
ScrollDown = "S"
Select = "F"                 # Recommended: avoids opening the CS2 buy menu with E in spawn buyzones
Prev = "Shift"
Exit = "Tab"

[WasdMenu]
FreezePlayer = false         # Keep false so players are not frozen while browsing menus
```

The footer hint at the bottom of `WasdMenu` uses `[Lang.en] SelectKey = "{0} - Select"`, so changing `Select = "F"` automatically updates the on-screen hint to `F - Select`.

---

## 5. `configs/admins.json` — Admin Permission Tiers

The [SSH wizard](SSH-Setup#admin-access) can grant access during installation or later through **Admin setup only**. Check the selected SteamID64 before choosing a role. Test access in game with `!wcsadmin`.

CounterStrikeSharp admin flags (`game/csgo/addons/counterstrikesharp/configs/admins.json`):

| Tier | How to Grant | Permissions |
| --- | --- | --- |
| **WCS Admin** | `@wcs/admin` flag in `admins.json` | Player management in `!wcsadmin` (XP, levels, bank levels, force race change, skill reset, Admin Settings, Validate Configs Dry-Run), `wcs_reload [validate]`, `wcs_playerinfo`, `wcs_top`, `wcs_list_races`, `wcs_list_items`, `wcs_give_xp`, `wcs_give_bank`, `wcs_set_race`, `wcs_set_level`, `wcs_set_bank`, `wcs_reset_skills`, `wcs_export_race`, `wcs_dump_player` |
| **Root Admin** | `@css/root` flag in `admins.json` **or** SteamID64 in `configs/wcs.json` (`admin_steam_ids`) | All WCS Admin permissions **plus** exclusive access to **WCS2 In-Game Updates** (`WCS2 Updates`, update alert on team join, `wcs_update_check`, `wcs_update` / `wcs_update_install`, download & install), **`Compare Default Configs`** (`wcs_sync_defaults [list\|patch\|all\|<file>]`), **`Backup SQLite Database`** (`wcs_db_backup`), **`XP Multiplier Event`** (`wcs_xp_multiplier`), `wcs_race_stats [csv\|reset]`, `wcs_admin_log`, `wcs_status`, `wcs_forget_player`, `wcs_export_player`, and `wcs_tracetest` |

Root admins can also use [`!rifttest list`](Skill-Effects#try-a-skill-effect) in game while alive. See [the admin menu and updater](Screenshots#administration).

### Admin & Maintenance Console Commands (Server Console / RCON / Admin)

| Command | Permission | Description |
| --- | --- | --- |
| `wcs_reload [validate]` | WCS Admin / Console / RCON | Live-reloads `wcs.json`, `gamedata.json`, `items.json`, `races/*.json`, `CS2MenuManager/config.toml`, `sv_tags`, and timers. Pass `validate` for a side-effect-free dry-run reporting skipped files, disabled races, unknown primitives/handlers, missing `default_race`, unknown `bot_excluded_races`, conflicting weapon lists, and clamped values with file/field paths. |
| `wcs_status` | Root Admin / Console / RCON | Prints a compact support/diagnostic summary (plugin version, races/categories/items, `default_race` check, database file & size, native tracer state, and loaded/total sessions; excludes secrets and SteamIDs). |
| `wcs_xp_multiplier [<0.1..10.0> [minutes]\|reset]` | Root Admin / Console / RCON | Queries, sets, or resets a temporary runtime XP multiplier event with optional UTC auto-expiry (presets also available in `!wcsadmin` -> **`XP Multiplier Event`**). |
| `wcs_playerinfo <name\|steamid64>` | WCS Admin / Console / RCON | Inspects an online or offline player's active race, level, prestige, total level, bank, and race breakdown. |
| `wcs_top [limit\|race] [limit]` | WCS Admin / Console / RCON | Prints the global or per-race leaderboard (`1..50`) to the console without exposing SteamID64s. |
| `wcs_list_races` | WCS Admin / Console / RCON | Lists all active and `[DISABLED]` races without truncation (exact keys, categories, required levels, and skill counts). |
| `wcs_list_items` | WCS Admin / Console / RCON | Lists all loaded shop items and reports any skipped invalid item entries. |
| `wcs_give_xp <name\|steamid64> <amount>` | WCS Admin / Console / RCON | Grants `1..100000` XP (without event multiplier) to a uniquely matched online player and writes an `admin_log` entry. |
| `wcs_give_bank <name\|steamid64> <levels>` | WCS Admin / Console / RCON | Grants `1..1000` Level Bank levels to a uniquely matched online player and writes an `admin_log` entry. |
| `wcs_set_race <name\|steamid64> <race_key>` | WCS Admin / Console / RCON | Force-changes a uniquely matched online player's active race and writes a `set_race` `admin_log` entry. |
| `wcs_set_level <name\|steamid64> <level>` | WCS Admin / Console / RCON | Sets an online player's active race level exactly (clamped to race cap, zeroes XP, trims skills if needed) and writes a `set_level` `admin_log` entry. |
| `wcs_set_bank <name\|steamid64> <levels>` | WCS Admin / Console / RCON | Sets an online player's Level Bank balance directly (`0..10000`) and writes a `set_bank` `admin_log` entry. |
| `wcs_reset_skills <name\|steamid64>` | WCS Admin / Console / RCON | Immediately resets a uniquely matched online player's skills (deliberate admin override ignoring `resetskills_next_round`) and writes a `reset_skills` `admin_log` entry. |
| `wcs_forget_player <steamid64> [confirm]` | Root Admin / Console / RCON | Previews (without `confirm`) or transactionally deletes (with `confirm`) all stored SQLite rows (`players`, `races`, `skills`) for a player, unloading any online session with a disconnect tombstone and logging `forget_player` with target SteamID in `admin_log`. |
| `wcs_export_player <steamid64>` | Root Admin / Console / RCON | Read-only JSON export of one player's stored profile, races, mastery, and skills to the console. |
| `wcs_export_race <race_key>` | WCS Admin / Console / RCON | Read-only JSON export of a loaded race definition (including skills and actions) for diagnostics. |
| `wcs_dump_player <name\|steamid64>` | WCS Admin / Console / RCON | Read-only JSON dump of an online player's live race, invested skills, and active shop items. |
| `wcs_admin_log [n]` | Root Admin / Console / RCON | Displays the latest `n` entries from the local SQLite `admin_log` audit table. |
| `wcs_db_backup` | Root Admin / Console / RCON | Flushes pending writes (aborting safely if flush cannot be confirmed) and creates a consistent timestamped online SQLite backup (`wcs2.backup-<UTC>.sqlite` via `VACUUM INTO`) next to the database, pruning older snapshots beyond `database_backup_keep` (default `5`). |
| `wcs_race_stats [csv\|reset]` | Root Admin / Console / RCON | Prints per-race balance statistics (picks = human spawns, human-vs-human kills/deaths/K-D; bots/suicides/world deaths excluded) from the local SQLite `race_stats` table, exports as CSV (`csv`), or clears counters (`reset`). |
| `wcs_hud_status [race_key]` | Root Admin / Console / RCON | Check [model readiness and recovery steps](Player-Models#check-model-loading), particle precache requests, HUD and menu state, race and skill counts, and clicks. Use `wcs_hud_status human_alliance` to inspect skill names and icons. |
| `wcs_update stable` / `wcs_update preview` | Root Admin / Console / RCON | Explicit channel switch. Preview requires a published pre-release. See [upgrade instructions](Upgrading-to-3.0). |
| `wcs_update_check` | Root Admin / Console / RCON | Triggers an immediate async GitHub release check. |
| `wcs_update` / `wcs_update_install` | Root Admin / Console / RCON | Checks GitHub (if no fresh update check is cached), downloads, enforces mandatory `SHA256SUMS.txt` verification, atomically installs the latest `WCS2` release (preserving `configs/` and `data/`), and triggers hot-reload. |
| `wcs_sync_defaults [list\|patch\|all\|<file>]` | Root Admin / Console / RCON | Lists pending `[NEW]`/`[UPDATED]` default configs (`list` / no args), patches missing top-level keys into `wcs.json` while preserving comments/values (`patch`, writes `wcs.json.bak` first), installs all pending defaults (`all`), or installs a specific default race / `items.json` from `defaults/configs/` and live-reloads `WCS2`. |
| `wcs_tracetest` | Root Admin / Console / RCON | Runs a live Source 2 Line + Player-BBox Hull trace diagnostic self-test (respects the `use_native_trace` kill-switch). |
| `wcs2_version` | Any / Console / RCON | Prints the currently running `WCS2` version. |
| `wcs_telemetry_status` | Root Admin / Console / RCON | Show reporting state, last report and available error details. |
| `wcs_telemetry_report` | Root Admin / Console / RCON | Request an immediate report when telemetry is enabled. |
