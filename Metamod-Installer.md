# WCS2 Installer for Metamod

**You need access to the CS2 server console**, including its startup output, and permission to restart the server. A hosting panel with a live server console works. In-game chat and the client developer console cannot run setup.

[Download the Linux x64 ZIP](https://github.com/dAn0id/wcs2-installer/releases/latest/download/wcs2-installer-linux-x64.zip) · [SHA-256](https://github.com/dAn0id/wcs2-installer/releases/latest/download/SHA256SUMS.txt) · [WCS2](https://github.com/dAn0id/wcs2)

## Install on a fresh server

1. Back up the server. Install [Metamod:Source 2 for CS2](https://www.metamodsource.net/downloads.php?branch=master) through your host or manually. Use a current KHook build. Start a map and check that `meta version` works in the server console.
2. Stop the server. Extract the ZIP **into `game/csgo/`**. Merge the `addons` folder, keeping existing files. Check the three paths below. With FTP, set the helper `wcs2-setup` to executable (755).
3. Start the server with a map. Watch **[WCS2 Setup]** in the server console. The first run automatically downloads missing packages, verifies SHA-256, checks paths and stages the files. Keep the server running until you see the result. Do not edit configs or run updaters at the same time.
4. When instructed, **fully restart CS2**. Load a map and wait for the runtime checks. Run `wcs_install_status` if you missed the output. Check `meta list`, `css_plugins list`, `mm_extra_addons` and `wcs_hud_status`. Look for WCS2, Workshop ID `3861001356` and ready model checks if enabled. Allow up to 90 seconds for mounting. Follow the reported map change or restart advice.
5. Join and try `!wcs`. To authorize an admin, verify the account yourself and enter `wcs_install_admin <SteamID64> CONFIRM` in the **server console**, replacing the placeholder with the 17-digit ID. Restart and try `!wcsadmin`. This grants only `@wcs/admin` and preserves other permissions. Keep console access private.

```text
game/csgo/
  addons/metamod/wcs2_installer.vdf
  addons/wcs2_installer/bin/linuxsteamrt64/wcs2_installer.so
  addons/wcs2_installer/bin/linuxsteamrt64/wcs2-setup
```

## Requirements and scope

Linux x86-64, a non-root CS2 account, a writable installation on one filesystem with hard links and file locking, and enough free space for downloads and staging. The host must allow native plugins, a local helper process, access to `/proc/self/fd`, HTTPS to GitHub release assets, trusted system CA certificates and Steam Workshop access. The helper is included. No SSH, system .NET, Go or Python installation is needed on the server.

New installs resolve the [latest stable WCS2 release](https://github.com/dAn0id/wcs2/releases/latest) through `api.github.com`. Setup accepts only the matching official Linux x64 ZIP and verifies its SHA-256 against the GitHub asset digest. If lookup or verification fails, setup stops before committing files. Normal starts never upgrade an installed WCS2 or query the API. The [pinned packages](https://github.com/dAn0id/wcs2-installer/blob/main/packages.json) cover CounterStrikeSharp with .NET 10, the CS2MenuManager shared library and MultiAddonManager. Existing components are recognized by required files. Their version and compatibility must still be checked in the console. The installer preserves other add-on IDs and registers WCS2 in `mm_extra_addons`, removing it from the client-only list. Server checks cannot verify a particular client's cached assets.

## Console and recovery

| Server command | What happens |
| --- | --- |
| `wcs_install_status` or `wcs_install_check` | Read-only file and registration checks. When complete, runtime diagnostics follow after about 12 seconds. |
| `wcs_install_repair CONFIRM` | Stage missing components and fill missing files for incomplete components. Conflicting binaries stop the operation. Back up first. |
| `wcs_install_admin <SteamID64> CONFIRM` | Update CounterStrikeSharp's `configs/admins.json`. Conflicting identities or malformed records stop the operation. |

- **No output** — Start a map, check `meta list`, the VDF path, file permissions and the host's native plugin policy. If the helper cannot run, use [SSH setup](https://github.com/dAn0id/wcs2/wiki/SSH-Setup) or [manual installation](https://github.com/dAn0id/wcs2/blob/main/MANUAL.md).
- **Download or hash failure** — Check network access, space and the current installer release. Never bypass verification. Run `wcs_install_check` and follow the instructions.
- **Missing runtime commands** — Review CS2 startup logs for library or version errors. Restore a matching dependency set before retrying. File checks alone do not prove that plugins loaded.
- **Interrupted commit** — Stop CS2. The `addons/wcs2_installer/incomplete` journal lists the staging area, configuration backup and planned additions. Restore your pre-install backup or reconcile each path before moving the journal aside. Never blindly delete all paths in the journal. Ordinary write errors attempt rollback. A process kill or power failure may require manual recovery.
- **Configuration backups** — Modified Workshop and admin files have a `backup-*` copy under `addons/wcs2_installer/`. Keep this directory private.

After installation, future starts only check status. Run `wcs_update stable` for WCS2 updates. To retire the installer entirely after verification, stop CS2, remove only `addons/metamod/wcs2_installer.vdf` and archive `addons/wcs2_installer/` securely. The installed plugins remain.
