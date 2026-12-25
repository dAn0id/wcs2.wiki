# Workshop player models

WCS2 3.6.2 includes six optional models for seven standard races. Terrorists wear red accents and Counter-Terrorists wear blue. WCS2 chooses the team variant automatically. Players normally receive the models with the same [Workshop item](https://steamcommunity.com/sharedfiles/filedetails/?id=3861001356) as the HUD and effects when they join.

## Models by race

| Race | Model | `player_model` in the race JSON |
| --- | --- | --- |
| [Archon Sorcerer](Archon-Sorcerer) | Archon Sorcerer | `models/wcs2/archon_sorcerer/archon_sorcerer.vmdl` |
| [Barbarian](Barbarian) | Barbarian | `models/wcs2/barbarian/barbarian.vmdl` |
| [Fat Guy](Fat-Guy) | Fat Guy | `models/wcs2/fat_guy/fat_guy.vmdl` |
| [Human Alliance](Human-Alliance) and [Field Medic](Field-Medic) | Metro Cop | `models/wcs2/metro_cop/metro_cop.vmdl` |
| [Pyromancer](Pyromancer) | Pyromancer | `models/wcs2/pyromancer/pyromancer.vmdl` |
| [Undead Scourge](Undead-Scourge) | White skeleton | `models/wcs2/undead_scourge/undead_scourge.vmdl` |

## Enable or disable models

**For the whole server**, open **!wcsadmin → Admin Settings → Custom Player Models**. The switch is on by default. To use standard CS2 agents for everyone, turn it off. You can also set `"custom_player_models_enabled": false` in `configs/wcs.json` and run `wcs_reload`.

**For one race**, use **Player model** in the [Race Builder](Creating-Custom-Races) or edit the top-level `player_model` field in its JSON file. Use the base path from the table. WCS2 supplies the team suffix and accepts only known models.

| Setting | Result |
| --- | --- |
| Field omitted | The seven race keys above inherit their bundled model, including on older installations. Other races use the standard agent. |
| `"player_model": ""` | Always use the standard agent for this race. |
| `"player_model": "models/wcs2/metro_cop/metro_cop.vmdl"` | Use Metro Cop on either team when available. |

**Race Builder 3.6.2** can omit the empty field when exporting Barbarian or Archon Sorcerer with **Default CS2 agent** selected. To disable the model for either race, check the exported JSON and add `"player_model": ""` if missing. Run `wcs_reload validate` before applying changes with `wcs_reload`.

## Check model loading

1. Check that `mm_extra_addons` contains `3861001356` once. Preserve all unrelated IDs. A client-only registration cannot supply server models. See [MultiAddonManager setup](SSH-Setup#shared-multiaddonmanager-profiles).
2. Wait at least 10 seconds after the map starts. Run `wcs_hud_status` from the server console, RCON or a root admin account.
3. Read the **Custom player models** line separately from the skill HUD status. A healthy server with models enabled reports the following.

```text
[WCS2] Custom player models enabled=True ready=True models=6/6 requested=6 verifiedModels=6
[WCS2] barbarian=OK archon_sorcerer=OK fat_guy=OK metro_cop=OK pyromancer=OK undead_scourge=OK
[WCS2] Both team variants passed the server checks.
```

The counters count models, each with two team variants. `verifiedModels` counts models whose required files passed the Workshop integrity check. `requested` counts models submitted for precache. WCS2 then tests the model path and handle on temporary server entities. Both variants must pass before WCS2 can use that model. With `models=5/6`, the five working models remain available even though `ready=False`.

## Map change or restart?

| Model status | What to do |
| --- | --- |
| `pending` | Wait for the first check at 2 seconds and the retry at 10 seconds. After a plugin hot reload, change the map to run precache. |
| `unverified` | Check the Workshop ID and download log. A failed attempt before Steam login can succeed later. WCS2 rechecks missing files for up to 90 seconds after map start. |
| `next-map` | The files passed verification after the precache window. Change the map when convenient, then check again after 10 seconds. |
| `failed:T`, `failed:CT` or `failed:T+CT` | CS2 could not resolve the indicated variant. If the files are current and the retry fails, restart the dedicated server and check again. |
| `failed:probe error` | Check the server log and entity limit. The test itself could not complete. |
| `failed:runtime error` | WCS2 encountered an error applying a model. Check the server log for the affected path and restore the standard agents if needed. |

A successful download can leave an older package mounted in a running server. For example, if the download finished during a map change, check for `next-map` first. If the following map still logs `ERROR_FILEOPEN` for current models, restart the dedicated server. WCS2 never forces a map change or restart during play.

These checks cover the server only. If just one player sees a missing model, ask them to restart CS2 and reconnect. If several players are affected, compare the Workshop version Steam is delivering with the server logs. See [Workshop troubleshooting](Panorama-HUD-and-Menus#server-setup).
