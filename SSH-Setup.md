# Install WCS2 over SSH

For a new server with console access, see the [recommended Metamod installer](Metamod-Installer). This alternative lets you select packages and review changes before installation.

Stop the target CS2 server and automatic restarts. Back up the server. Run the command from any directory as the server owner or root.

## Select a server

The wizard uses the current directory if it is a CS2 server root or its `game` directory. Otherwise, it checks running CS2 processes and common installation locations, including home directories, `/srv`, `/opt`, and common hosting panel volumes. No particular server manager is required.

Use the arrow keys to select a server and press Enter. The first line shows status, game port and hostname. The second shows the owner and installation path. Check the full path before confirming.

The wizard reads the hostname and game port independently. Launch arguments of the matching CS2 process take priority, followed by AMP instance settings when present and then direct settings in `csgo/cfg/server.cfg`. **Unknown server** and **:?** indicate missing information. Runtime changes, external port mappings and settings loaded from other files may differ. The wizard makes no network queries to game servers.

**RUNNING** means the wizard detected a live CS2 process. Stop it through your usual manager and rescan. Other entries show **WCS2** if the plugin DLL is present or **CS2** otherwise. The wizard never stops a server during discovery.

The scan has time, depth and entry limits. For missing instances, select **Enter a game path manually**. Use a server root or a game directory containing both `csgo/gameinfo.gi` and `bin/linuxsteamrt64/cs2`. Leave the path blank to rescan.

## Run setup

When started as root the wizard asks before permanently switching to the owner of `game/csgo` for the remainder of setup. Check that the account is correct. If the server itself belongs to root, set up a dedicated owner first. A different unprivileged user can sign in as the server owner or run the launcher with `sudo sh` if authorized.

```sh
(setup=$(curl -fsSL https://raw.githubusercontent.com/dAn0id/wcs2/main/setup.sh) && sh -c "$setup")
```

Use an interactive terminal such as PuTTY with `curl` and CA certificates installed. The [shell launcher](https://github.com/dAn0id/wcs2/blob/main/setup.sh) checks for Python 3.9+ and offers to install it on supported systems. Only that package installation may need `sudo`. You can review the [wizard](https://github.com/dAn0id/wcs2/blob/main/setup.py) before running it.

1. Choose a [shared MultiAddonManager profile](#shared-multiaddonmanager-profiles). Press **Enter** to keep Preserve, then **Enter** for Recommended to check Metamod, CounterStrikeSharp with .NET 10, CS2MenuManager, MultiAddonManager and WCS2. Use **C** for Custom, then the **arrow keys** and **Space** to select components.
2. Confirm the download. Review the file changes and type **INSTALL** to apply them.
3. Optionally configure admin access as described below.
4. Start CS2. Check `meta list`, `css_plugins list` and `wcs_hud_status` in the server console. Join and type `!wcsadmin` if you configured admin access, or `!wcs` to check Panorama.

The wizard registers [Workshop item 3861001356](https://steamcommunity.com/sharedfiles/filedetails/?id=3861001356) in `mm_extra_addons` for the server and clients. Players normally receive the HUD and particles when they connect.

The launcher supports apt-get, dnf, pacman and zypper. Only package management uses sudo when needed. On restricted hosts ask an administrator to install Python first. System package changes are separate from WCS2 rollback.

## Shared MultiAddonManager profiles

WCS2 and [CS2-AdvancedAdmin](https://github.com/dAn0id/CS2-AdvancedAdmin) use the same `game/csgo/cfg/multiaddonmanager/multiaddonmanager.cfg`. Pick **Preserve** when another installer already configured the server. **Development** and **Production** change the following seven settings for every add-on on this server.

| Setting | Preserve (default) | Development | Production |
| --- | --- | ---: | ---: |
| `mm_extra_addons_timeout` | Unchanged | 15 | 15 |
| `mm_addon_connection_timeout` | Unchanged | 60 | 60 |
| `mm_addon_mount_download` | Unchanged | 1 | 1 |
| `mm_cache_clients_with_addons` | Unchanged | 0 | 1 |
| `mm_cache_clients_duration` | Unchanged | 0 | 3600 |
| `mm_block_disconnect_messages` | Unchanged | 1 | 1 |
| `mm_addon_debug` | Unchanged | 1 | 0 |

All three profiles register WCS2 `3861001356` once in `mm_extra_addons` and remove only that ID from `mm_client_extra_addons`. WCS2 keeps other IDs on their existing lists and never adds AdvancedAdmin `3861642963` on its own. If both are installed and no other items are present, the lists can look like this.

```cfg
mm_extra_addons "3861001356,3861642963"
mm_client_extra_addons ""
```

In Custom mode, select **MultiAddonManager / WCS2** (option 7) to apply the profile. This is separate from installing the MultiAddonManager binaries (option 4). To change only the shared configuration, select option 7 alone. The wizard shows pending changes before you type **INSTALL**. Ambiguous settings require manual review.

To preselect a profile, run `sh setup.sh install --game /srv/cs2/game --profile production` from a local checkout. This remains interactive. Omit the flag for the profile menu. The in-game updater migrates only existing WCS2 registrations and leaves the shared profile settings alone.

## Diagnose Workshop downloads

Run the following command from a checkout with Python 3.9 or newer. Substitute the server path and a current CS2 console log. The diagnostic runs without changing server files or starting the game.

```sh
python3 -I setup.py doctor --game /srv/cs2/game --profile development --console-log /path/to/console.log
```

Omit `--profile` to accept any shared settings. Use `--profile production` or `--profile development` to check the seven values. Without `--console-log`, the command checks installation files and registration only. The optional log check reads the last 4 MiB and looks for the WCS2 search path and unresolved failures.

Before Steam login, a download can fail to start. MultiAddonManager retries after login. The diagnostic tracks each Workshop ID separately. A later **started** event clears the initial start failure. Only **completed** confirms a successful download in the supplied log. An unrelated ID cannot clear the failure.

With `mm_addon_mount_download 1`, MultiAddonManager requests downloads on mount. Steam determines which version it delivers. An already installed add-on may update without an automatic map reload. Restart CS2 and reconnect to verify changes with `wcs_hud_status` and `!wcs`.

## Admin access

Skip this step to leave permissions unchanged. If CounterStrikeSharp is already installed, you can rerun the wizard with CS2 stopped and select **Admin setup only**.

1. Enter a SteamID64 directly, or select **Identify me by joining this server**. The second option reads recent connections from the default WCS2 SQLite database. Use direct entry for other database paths.
2. With any server manager, start the server when prompted, connect, check that `!wcs` opens, disconnect and stop the server. An optional automatic start and stop is available for detected, stopped AMP instances configured to start the application. No server manager is required.
3. Select your account by SteamID64. Verify the complete ID against your Steam account. Other players can copy your name.
4. Choose **WCS Admin only** for `@wcs/admin` or **CounterStrikeSharp Root + WCS Admin** for full access including updates. Existing permissions are retained. Selecting a role grants it immediately. The wizard backs up existing `addons/counterstrikesharp/configs/admins.json` before editing. Start the server and check `!wcsadmin`.

Admin setup is separate from package installation. Cancelling it leaves installed components in place.

## Keyboard controls

Press **C** for an empty Custom selection or **Space** to adjust the recommended list. Use **Up/Down** and **Space** to toggle individual components. **R** restores the recommended list. **Q** cancels. Scroll through the plan with the arrow keys or **Page Up/Down** before confirming.

For the full checklist use at least 68 columns and 19 rows. Small terminals and systems without curses use line prompts. In that mode, **C** accepts component numbers such as **5** for WCS2 alone or **6,7** for both registrations. Use **B** to go back. Verify skipped dependencies yourself.

| Option | Recommended installation |
| --- | --- |
| 1 | Metamod:Source 2.0 build 1494 |
| 2 | CounterStrikeSharp 1.0.381 with the .NET 10 runtime |
| 3 | CS2MenuManager 1.0.43 shared library only |
| 4 | MultiAddonManager 1.7.5 for SteamRT3 |
| 5 | WCS2 3.6.2 Linux x64 |
| 6 | Register Metamod before Game csgo in gameinfo.gi |
| 7 | Register WCS2 in mm_extra_addons and apply the chosen shared settings |

For SteamRT4, install the matching [MultiAddonManager build](https://github.com/Source2ZE/MultiAddonManager/releases) separately and skip option 4.

## Understand the scan

- **Detected** means the key files exist. The displayed versions are installation targets. The scan cannot prove that a plugin loads.
- **Partial** means some key files are missing. **Not detected** means none of the checked files were found.
- **Configured** registrations are skipped by Recommended. **Needs setup** indicates a missing entry. **Review** indicates a file the wizard cannot safely edit. Correct it or exclude that setting in Custom.

Recommended downloads and verifies all five packages, including detected ones. Matching files stay in place. If the build matches, missing files such as a CounterStrikeSharp loader can be restored. The wizard preserves edited configuration files. If CS2 is still running, stop it before proceeding. Process detection depends on Linux process visibility.

## Verify the installation

Start CS2 and run these commands in the **server console**.

```text
meta list
css_plugins list
wcs2_version
mm_extra_addons
wcs_hud_status
wcs_reload validate
```

Check for CounterStrikeSharp, MultiAddonManager and WCS2. Join and check **!wcsadmin** if you granted access, then test **!wcs** and **!settings**. See [Panorama setup](Panorama-HUD-and-Menus) if the interface is missing.

After 10 seconds, check the **Custom player models** line in `wcs_hud_status`. See [model diagnostics](Player-Models#map-change-or-restart) if fewer than six models are ready.

## Recovery and maintenance

- Existing WCS2 player data and custom JSON stay in place. Metamod setup checks only the CS2 loader and CS2 module in `linuxsteamrt64`. Other games such as Blade are ignored. If both files exist and differ from the recommended pair, keep them only after verifying Metamod 2.x with `meta version`. Otherwise type `REPLACE` to schedule a backup and replacement of the CS2 pair. The final `INSTALL` confirmation still applies. For other packages with conflicting binaries, runtime versions or loaders, press Enter to cancel or type `KEEP` to skip the whole package. Skipping a partial installation leaves it incomplete. Verify compatibility before continuing. Use the [upgrade guide](Upgrading-to-3.0) for existing WCS2 installations.
- Preflight errors leave server files unchanged. On a write error the wizard attempts to restore edited files, remove newly installed files and remove newly created empty directories. If any step fails it reports **Rollback incomplete** and the backup path. A power loss or forced kill can prevent automatic recovery. After an interruption keep CS2 stopped. Check the printed hidden backup directory under game. It contains original edited files and a new-files.txt list relative to csgo. Review and remove only newly installed files from that run, then restore the saved files to their matching csgo paths. This is not a full database backup.
- After a CS2 update, check Metamod registration. If the game replaced gameinfo.gi, run Custom option **6** again.
- On a checksum failure, stop and check the upstream release. Never bypass verification.
