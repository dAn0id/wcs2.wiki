# WCS2 Installer for Metamod

**You need access to the CS2 server console**, including its startup output, and permission to restart the server. A hosting panel with a live server console works. In-game chat and the client developer console cannot run setup.

[Download the Linux x64 ZIP](https://github.com/dAn0id/wcs2-installer/releases/latest/download/wcs2-installer-linux-x64.zip?v=1.0.4) · [SHA-256](https://github.com/dAn0id/wcs2-installer/releases/latest/download/SHA256SUMS.txt?v=1.0.4) · [WCS2](https://github.com/dAn0id/wcs2)

## Install and activate Metamod

Back up your server. If your host already installed Metamod, run `meta version` in the **server console**. If it reports a current 2.0 build, skip to **Install WCS2**.

1. Stop CS2. On the [official Metamod:Source Dev Builds page](https://www.metamodsource.net/downloads.php?branch=master), select **Linux** under the latest **2.0** build. [Build 1494 for Linux](https://mms.alliedmods.net/mmsdrop/2.0/mmsource-2.0.0-git1494-linux.tar.gz) was current when this guide was updated. If a newer build is listed, use it.
2. Extract the `.tar.gz` archive. Copy the entire `addons` folder into `game/csgo/`, merging any existing folders. Check that these two files are present.

```text
game/csgo/
└── addons/
    └── metamod/
        └── bin/
            └── linuxsteamrt64/
                ├── libserver.so
                └── metamod.2.cs2.so
```

3. Open `game/csgo/gameinfo.gi`. In `SearchPaths`, add `Game csgo/addons/metamod` directly below `Game_LowViolence csgo_lv` and above `Game csgo`. Add it only once. Keep the rest of the file unchanged.

```text
SearchPaths
{
    Game_LowViolence    csgo_lv
    Game                csgo/addons/metamod
    Game                csgo
    Game                core
    Mod                 csgo
    // Remaining entries unchanged
}
```

4. Save the file, start CS2 and load a map. Run `meta version` and then `meta list` in the **server console**. An empty plugin list is normal on a fresh install. If CS2 reports an unknown command, check the two file paths and the order in `SearchPaths` before proceeding.

## Install WCS2

**Check ownership before starting setup.** The Linux user running the CS2 game server must own `game/csgo/addons/metamod/` and be able to write to it. Check with `ls -ld game/csgo/addons/metamod` after uploading the files. If the owner differs, use your hosting panel to reset ownership or ask your host to assign the directory to the game server user.

1. Stop the server. Extract the WCS2 Installer ZIP **into `game/csgo/`**. Merge the `addons` folder, keeping existing files. Check the three paths below. With FTP, set the helper `wcs2-setup` to executable (755).
2. Start the server with a map. On a fresh installation, look for `[WCS2 Setup] WCS2 Installation starts in 10 seconds...` in the server console. The countdown updates once per second. Regular restarts skip it. Setup then automatically downloads missing packages, verifies SHA-256, checks paths and stages the files. Keep the server running until you see the result. Do not edit configs or run updaters at the same time.
3. When instructed, **fully restart CS2**. Load a map and run `wcs_install_status` in the server console. Wait for the final result.

```text
[WCS2 Setup] ========================================
[WCS2 Setup] SUCCESS! WCS2 is installed and ready.
[WCS2 Setup] NEXT: Join your server and type !wcs.
[WCS2 Setup] Optional: Run wcs_install_admin to select a connected player.
[WCS2 Setup] This grants BOTH @wcs/admin and @css/root. Verify the SteamID64 before confirming.
[WCS2 Setup] ========================================
```

4. Once setup confirms readiness, join and type `!wcs`. If the result is pending, check `wcs_hud_status` and `mm_extra_addons` for Workshop ID `3861001356`. Allow 90 seconds for mounting, follow any map change or restart advice and repeat `wcs_install_status`. A file check alone cannot confirm server readiness.
5. For optional admin permissions, follow [Choose an admin](#choose-an-admin) below.

```text
game/csgo/
  addons/metamod/wcs2_installer.vdf
  addons/wcs2_installer/bin/linuxsteamrt64/wcs2_installer.so
  addons/wcs2_installer/bin/linuxsteamrt64/wcs2-setup
```

## Requirements and scope

Linux x86-64, a non-root CS2 account, a writable installation on one filesystem with hard links and file locking, and enough free space for downloads and staging. The host must allow native plugins, a local helper process, access to `/proc/self/fd`, HTTPS to GitHub release assets, trusted system CA certificates and Steam Workshop access. The helper is included. No SSH, system .NET, Go or Python installation is needed on the server.

New installs resolve the [latest stable WCS2 release](https://github.com/dAn0id/wcs2/releases/latest) through `api.github.com`. Setup accepts only the matching official Linux x64 ZIP and verifies its SHA-256 against the GitHub asset digest. If lookup or verification fails, setup stops before committing files. Normal starts never upgrade an installed WCS2 or query the API. The [pinned packages](https://github.com/dAn0id/wcs2-installer/blob/main/packages.json) cover CounterStrikeSharp with .NET 10, the CS2MenuManager shared library and MultiAddonManager. Existing components are recognized by required files. Their version and compatibility must still be checked in the console. The installer preserves other add-on IDs and registers WCS2 in `mm_extra_addons`, removing it from the client-only list. Server checks cannot verify a particular client's cached assets.

## Choose an admin

**This grants both `@wcs/admin` and `@css/root`**, including full CounterStrikeSharp access and WCS2 updates. Only use this for a trusted server administrator. Keep console access private.

1. Join the server, then run `wcs_install_admin` in the server console. The list shows authenticated Steam players with their number and SteamID64. If it is empty, wait for authentication and run the command again.
2. Run `wcs_install_admin 1` to preview player 1. Replace `1` with the number from your list. **Verify the SteamID64** against the player's Steam account. Display names can be duplicated.
3. Enter the confirmation shown, for example `wcs_install_admin 1 CONFIRM`. A new list cancels the previous selection. If two minutes pass or the player disconnects, start again with `wcs_install_admin`.
4. Once both flags are verified in `admins.json`, setup removes its Metamod VDF, plugin, helper and installation marker. Existing permissions and configuration backups remain. An account with both flags already present also counts as success.
5. **Fully restart CS2** to unload the installer and activate permissions. Rejoin and test `!wcsadmin`. For additional admins use CounterStrikeSharp's `admins.json`.

For an offline player, preview `wcs_install_admin <SteamID64>`, verify the account, then run `wcs_install_admin <SteamID64> CONFIRM`. This grants the same two permissions and removes the installer. A direct confirmation without a preview is rejected.

## Console and recovery

| Server command | What happens |
| --- | --- |
| `wcs_install_status` or `wcs_install_check` | Checks runtime commands, active Workshop ID, skills, HUD, enabled models, required files and saved Workshop registration. Missing or unrecognized HUD output prevents a success message. |
| `wcs_install_repair CONFIRM` | Stage missing components and fill missing files for incomplete components. Conflicting binaries stop the operation. Back up first. |
| `wcs_install_admin` | List authenticated players and preview the grant. Conflicting identities or malformed records stop the operation. |

- **No output** — Start a map, check `meta list`, the VDF path, file permissions and the host's native plugin policy. If the helper cannot run, use [SSH setup](https://github.com/dAn0id/wcs2/wiki/SSH-Setup) or [manual installation](https://github.com/dAn0id/wcs2/blob/main/MANUAL.md).
- **Download or hash failure** — Check network access, space and the current installer release. Never bypass verification. Run `wcs_install_check` and follow the instructions.
- **Missing runtime commands** — Review CS2 startup logs for library or version errors. Restore a matching dependency set before retrying. File checks alone do not prove that plugins loaded.
- **Interrupted commit** — Stop CS2. The `addons/wcs2_installer/incomplete` journal lists the staging area, configuration backup and planned additions. Restore your pre-install backup or reconcile each path before moving the journal aside. Never blindly delete all paths in the journal. Ordinary write errors attempt rollback. A process kill or power failure may require manual recovery.
- **Configuration backups** — Modified Workshop and admin files have a `backup-*` copy under `addons/wcs2_installer/`. Keep this directory private.

If you skip admin setup, future starts only check status. Run `wcs_update stable` for WCS2 updates. To retire the installer entirely after verification, stop CS2, remove only `addons/metamod/wcs2_installer.vdf` and archive `addons/wcs2_installer/` securely. The installed plugins remain.
