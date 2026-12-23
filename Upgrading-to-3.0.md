# Upgrading to WCS2 3.2.0

Back up WCS2 and SQLite before switching channels. Run `wcs_update stable` from 3.0.x, 3.1.x or a 3.1 preview. The updater or first plugin load moves existing registrations to the server mount. Confirm that `3861001356` occurs once in `mm_extra_addons`. Other IDs stay in place. Changed files have a sibling `multiaddonmanager.cfg.wcs2-*.bak` backup. Missing registrations require manual setup or the SSH installer.

Restart CS2 after a mount change and reconnect. If the migration ran at startup, restart once more to apply it. Version 3.2 uses the same server mount as 3.1. SQLite schema 12 stores effect quality per player. Keep a matching database backup before rolling back. See [particle checks](https://github.com/dAn0id/wcs2/blob/main/hud/Skill-Effects.md).

### Before updating

1. Keep CS2MenuManager installed for classic fallback. Check Metamod, CounterStrikeSharp 1.0.381+ with the .NET 10 runtime and CS2MenuManager 1.0.43+.
2. Install [MultiAddonManager](https://github.com/Source2ZE/MultiAddonManager/releases). Add [Workshop item 3861001356](https://steamcommunity.com/sharedfiles/filedetails/?id=3861001356) to `mm_extra_addons` and remove just that ID from `mm_client_extra_addons` in `game/csgo/cfg/multiaddonmanager/multiaddonmanager.cfg`. See [configuration examples for new and existing servers](https://github.com/dAn0id/wcs2/blob/main/MANUAL.md#configure-multiaddonmanager). Append the ID to existing comma-separated entries. Apply the same value to the running server or restart. Players receive the add-on when joining a correctly configured server.
3. Schedule a quiet period. Run `wcs_db_backup` on supported versions and keep a copy outside the plugin directory. For a full recovery point stop the server, copy the entire `plugins/WCS2/` folder including `configs/` and `data/`, then start it again. A live copy of the SQLite file alone may omit changes from its WAL.

### Install and verify

| Installed version | Server console or RCON |
| --- | --- |
| 2.1.0 | `wcs_update` |
| 2.1.1, 3.0.x or a 3.1 preview | `wcs_update stable` |
| Older installation without a compatible updater | With the server stopped, extract the [Linux x64 release](https://github.com/dAn0id/wcs2/releases/latest) into `game/csgo/addons/counterstrikesharp/plugins/`, then restart. Test a copy first. |

Wait for checksum verification and installation. Restart if hot reload is disabled. Check `wcs2_version`, `css_plugins list`, `meta list`, `mm_extra_addons`, `wcs_hud_status` and `wcs_reload validate`. Reconnect and open `!wcs` and `!settings`. If client assets are stale, restart CS2. A server-side ready flag cannot confirm client rendering.

SQLite migration runs on load. The new `players.kill_recap_seconds` column defaults to 7. Existing recap preferences and progression remain in place. No manual SQL or intermediate release is needed for 2.1.x. Customized JSON remains in place and the bundled HTML builder refreshes automatically. Review `wcs_sync_defaults list` before merging new items. Installing a default file can replace custom edits.

For rollback, stop the server, preserve the failed installation separately, restore the matched plugin, configuration and database backup together, then restart. A channel switch alone does not revert database changes. Use `wcs_update preview` only when a preview is published.

### Automatic configuration updates from 3.0.4

On the first plugin load after a version change, WCS2 automatically adds missing top-level keys from the bundled defaults to `configs/wcs.json`. Existing values and comments stay intact. No admin confirmation is required.

WCS2 creates `wcs.json.bak` before changing the file. If parsing or backup fails, the file is left unchanged and the check runs again on the next plugin load. Use `wcs_sync_defaults patch` for a manual check at any time. This does not merge shop items or race files.

### Verified upgrade paths

We tested direct updates from 2.1.0 and 2.1.1 to 3.0.0 on a Linux x64 game server using the built-in updater. Each test started with a separate copy of the same 2.1.0 SQLite backup. Both installations passed checksum verification and hot reload. All rows and values in the original columns of all six tables matched the backup. SQLite checks passed, the new recap duration defaulted to 7 seconds, and all existing JSON files were unchanged. Versions before 2.1.0 were not tested.
