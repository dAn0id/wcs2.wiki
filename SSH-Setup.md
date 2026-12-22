# Install WCS2 over SSH

Stop the CS2 dedicated server, disable automatic restarts and back up your installation. Log in as the account that owns the server files. On managed hosts, check the instance path and service account first. No root privileges are required.

Use Linux x86-64, a working CS2 installation, Python 3.9 or newer, curl, trusted CA certificates and a writable game directory. PuTTY and OpenSSH work with a normal interactive terminal. Do not pipe answers into the wizard.

> **Tip:** Check your Python version with `python3 --version` (3.9 or newer required). On Debian or Ubuntu, install missing prerequisites with `sudo apt update && sudo apt install python3 curl ca-certificates`. Run the wizard as the server owner without `sudo`.

Run the WCS2 setup wizard from your SSH terminal.

```sh
(setup=$(curl -fsSL https://raw.githubusercontent.com/dAn0id/wcs2/main/setup.py) && python3 -I -c "$setup")
```

This downloads the [installer](https://github.com/dAn0id/wcs2/blob/main/setup.py) from main into memory and runs it only after curl reports a successful download. Review the script first. For a reproducible installation, substitute a reviewed commit SHA for main in the URL.

## Choose a target and components

1. Start inside the server root or its game directory for automatic detection. Otherwise enter the path containing `csgo/gameinfo.gi`, for example `/srv/cs2/game`. Verify the displayed path. Enter **q** to quit if it points to another instance.
2. Review the scan. Press **Enter** or **R** for Recommended, **C** for Custom or **Q** to quit. Numbers appear only inside Custom. Press **B** there to return to mode selection. Custom accepts a comma-separated list. For example, choose **5** for WCS2 alone on a prepared server or **6,7** to repair both registrations. Skipped dependencies must already be available.
3. Confirm that CS2 is stopped with **y**. The wizard downloads the selected packages, checks pinned SHA-256 hashes and prepares the changes. Type **INSTALL** to apply them.

| Option | Recommended installation |
| --- | --- |
| 1 | Metamod:Source 2.0 build 1494 |
| 2 | CounterStrikeSharp 1.0.381 with the .NET 10 runtime |
| 3 | CS2MenuManager 1.0.43 shared library only |
| 4 | MultiAddonManager 1.7.5 for SteamRT3 |
| 5 | WCS2 3.0.2 Linux x64 |
| 6 | Register Metamod before Game csgo in gameinfo.gi |
| 7 | Append Workshop item 3861001356 to mm_client_extra_addons while keeping existing IDs |

For SteamRT4, install the matching [MultiAddonManager build](https://github.com/Source2ZE/MultiAddonManager/releases) separately and skip option 4. The wizard does not install OS packages, change admin permissions or start the server.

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
wcs_hud_status
wcs_reload validate
```

Check for CounterStrikeSharp, MultiAddonManager and WCS2. Join the server and open **!wcs** and **!settings**. See [Panorama setup](Panorama-HUD-and-Menus) if the interface is missing.

## Recovery and maintenance

- Existing WCS2 player data and custom JSON stay in place. Metamod setup checks only the CS2 loader and CS2 module in `linuxsteamrt64`. Other games such as Blade are ignored. If both files exist and differ from the recommended pair, keep them only after verifying Metamod 2.x with `meta version`. Otherwise type `REPLACE` to schedule a backup and replacement of the CS2 pair. The final `INSTALL` confirmation still applies. For other packages with conflicting binaries, runtime versions or loaders, press Enter to cancel or type `KEEP` to skip the whole package. Skipping a partial installation leaves it incomplete. Verify compatibility before continuing. Use the [upgrade guide](Upgrading-to-3.0) for existing WCS2 installations.
- Preflight errors leave server files unchanged. On a write error the wizard attempts to restore edited files, remove newly installed files and remove newly created empty directories. If any step fails it reports **Rollback incomplete** and the backup path. A power loss or forced kill can prevent automatic recovery. After an interruption keep CS2 stopped. Check the printed hidden backup directory under game. It contains original edited files and a new-files.txt list relative to csgo. Review and remove only newly installed files from that run, then restore the saved files to their matching csgo paths. This is not a full database backup.
- After a CS2 update, check Metamod registration. If the game replaced gameinfo.gi, run Custom option **6** again.
- On a checksum failure, stop and check the upstream release. Never bypass verification.