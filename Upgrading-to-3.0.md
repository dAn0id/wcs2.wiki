# Upgrading to WCS2 3.6.2

Use this guide to move to [WCS2 3.6.2](https://github.com/dAn0id/wcs2/releases/tag/v3.6.2). For a new installation use the [SSH wizard](SSH-Setup). The wizard keeps conflicting WCS2 binaries separate from new downloads. Use the in-game updater for existing installations.

### Before updating

1. Keep CS2MenuManager installed for classic fallback. Check Metamod, CounterStrikeSharp 1.0.381+ with the .NET 10 runtime and CS2MenuManager 1.0.43+.
2. Check [MultiAddonManager](https://github.com/Source2ZE/MultiAddonManager/releases). Include `game/csgo/cfg/multiaddonmanager/multiaddonmanager.cfg` in your backup. See [Workshop migration](#workshop-migration) below.
3. Schedule a quiet period. Run `wcs_db_backup` on supported versions and keep a copy outside the plugin directory. For a full recovery point stop the server, copy the entire `plugins/WCS2/` folder including `configs/` and `data/`, then start it again. A live copy of the SQLite file alone may omit changes from its WAL.

### Install and verify

| Installed version | Server console or RCON |
| --- | --- |
| 2.1.0 | `wcs_update` |
| 2.1.1, 3.0.x through 3.6.1 or a 3.1 preview | `wcs_update stable` |
| Older installation without a compatible updater | With the server stopped, extract the [Linux x64 release](https://github.com/dAn0id/wcs2/releases/latest) into `game/csgo/addons/counterstrikesharp/plugins/`, then restart. Test a copy first. |

Root admins can also open **WCS2 Updates** in `!wcsadmin`. [The updater](Screenshots#administration) refreshes the version display after a check. Wait for checksum verification and installation.

### Workshop migration

The updater or first plugin load moves existing WCS2 registrations to `mm_extra_addons` for both server and clients. Keep Workshop item `3861001356` in `mm_extra_addons` for 3.6.2. Other IDs stay in place. Changed files have a sibling `multiaddonmanager.cfg.wcs2-*.bak` backup. If the ID is missing from both lists, follow [server setup](Panorama-HUD-and-Menus#server-setup).

Restart the dedicated server after updating. If migration ran during startup, restart once more to apply the mount. Reconnect after the Workshop update reaches clients.

### Verify player models

Version 3.6.2 uses the same Workshop package as 3.6.1. Existing race files inherit the [bundled models](Player-Models#models-by-race) unless they specify their own selection. Set `"player_model": ""` on a race to keep standard agents, or disable **Custom Player Models** under **!wcsadmin → Admin Settings** for the whole server.

Run `wcs_hud_status` at least 10 seconds after map start. If any models are unavailable, [check the reported status](Player-Models#map-change-or-restart) before changing maps or restarting again.

### Check custom files after updating

Open **!wcsadmin → Compare Default Configs**. Existing shop and race files keep local changes. Merge the new categories and nine additional items from [items.json](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/items.json) when upgrading from 3.2. Review the damage types in the race templates so resistances work as intended. Check that [Fat Guy](Fat-Guy) is available at total level 100.

Run `wcs_reload validate` before applying edits with `wcs_reload`. Check the Economy category in `!shop` and test `!rifttest slam` as a root admin after reconnecting.

### Verify and recover

Check `wcs2_version`, `css_plugins list`, `meta list`, `mm_extra_addons`, `wcs_hud_status` and `wcs_reload validate`. Reconnect and open `!wcs` and `!settings`. If client assets are stale, restart CS2. A server-side ready flag cannot confirm client rendering. Follow the [two-player effect check](Skill-Effects#two-player-test).

SQLite migration runs on load. Schema 12 stores visual quality in `players.effect_quality` with High as the default. Schema 11 added skill sound preferences. Players upgrading from 2.1.x also get a seven-second default kill recap. Existing recap preferences and progression remain in place. No manual SQL or intermediate release is needed for 2.1.x. Customized JSON remains in place and the bundled HTML builder refreshes automatically. Review `wcs_sync_defaults list` before merging new items. Installing a default file can replace custom edits.

For rollback, stop the server, preserve the failed installation separately, restore the matched plugin, configuration and database backup together, then restart. A channel switch alone does not revert database changes. Use `wcs_update preview` only when a preview is published.

### Automatic configuration updates from 3.0.4

On the first plugin load after a version change, WCS2 automatically adds missing top-level keys from the bundled defaults to `configs/wcs.json`. Existing values and comments stay intact. No admin confirmation is required.

WCS2 creates `wcs.json.bak` before changing the file. If parsing or backup fails, the file is left unchanged and the check runs again on the next plugin load. Use `wcs_sync_defaults patch` for a manual check at any time. This does not merge shop items or race files.

### Verified upgrade paths

We tested direct updates from 2.1.0 and 2.1.1 to 3.0.0 on a Linux x64 game server using the built-in updater. Each test started with a separate copy of the same 2.1.0 SQLite backup. Both installations passed checksum verification and hot reload. All rows and values in the original columns of all six tables matched the backup. SQLite checks passed, the new recap duration defaulted to 7 seconds, and all existing JSON files were unchanged. Versions before 2.1.0 were not tested.
