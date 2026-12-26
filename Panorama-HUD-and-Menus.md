# Panorama HUD and menus

[See the menus](Screenshots#player-menus) · [Effects and audio](Skill-Effects) · [Server setup](#server-setup)

## Play with the skill bar

Open `!wcs` for the main menu. The bar shows your active race, level, race prestige and XP progress. Chat and the scoreboard show total prestige across all races.

- **Skill ranks** appear in the corner of each tile. A highlight marks an upgrade and a special border marks a maxed skill.
- **Cooldowns** appear over the icon. Abilities and ultimates count down independently. A highlight marks ultimate readiness. The ready chime has its own switch.
- **Position** can be changed between bottom right and bottom center for the session. A 1.5-second preview shows the new location.
- **More than six skills** are shown in rotating groups every six seconds. Five-skill and six-skill races fit on one bar.

The gold badge to the right of the level (for example, **Lvl. 24** followed by **+1 SP**) shows unspent points for the active race. Automatic hit, defense and kill skills flash when triggered. Rapid hits share a flash. The bar hides during the final match panel and returns for living players after a revive or a new round.

A shield bar above XP shows remaining protection. Blue feedback indicates shield hits. Skill damage numbers appear on hits and green numbers show personal healing.

## Shop categories

Open [`!shop`](Shop-Items) and choose a category in the sidebar. Classic menus use submenus. Equipment at its ownership limit disappears until it leaves your inventory.

## Spend skill points

Open `!spendskills` or `!spend`. Select **+1** to spend a point or **Spend Evenly** to distribute available points. **Refund Point** opens the refund menu. Close a Panorama menu with the upper-right button or `!wcsclose`. Escape opens CS2's own menu.

[![Human Alliance skill ranks and descriptions](https://raw.githubusercontent.com/dAn0id/wcs2/main/assets/screenshots/previews/spend-skills.webp)](Screenshots#player-menus)

## Personal settings

Open `!settings` to change [effect visibility and audio](Skill-Effects), enable Inspect activation where allowed, or adjust notifications. Kill Recap can be disabled or shown for 3, 5, 7, 10 or 15 seconds. The default is 7 seconds. Respawning closes the recap.

Panorama is the default interface. Technical failures can activate classic menus. The classic menu style appears only during fallback, and the confirmation key applies to WASD navigation. Reading a menu without clicking does not trigger fallback.

## Server setup

The [recommended Metamod installer](Metamod-Installer) and [SSH wizard](SSH-Setup) configure the Workshop mount. For manual setup, install [MultiAddonManager](https://github.com/Source2ZE/MultiAddonManager/releases) and edit `game/csgo/cfg/multiaddonmanager/multiaddonmanager.cfg`.

If [WCS2](https://steamcommunity.com/sharedfiles/filedetails/?id=3861001356) is the only Workshop add-on, use these lines.

```cfg
mm_extra_addons "3861001356"
mm_client_extra_addons ""
```

**Already using other add-ons?** Keep every other ID. Move only `3861001356` to the shared list so the server can precache particles. See the [before and after example](https://github.com/dAn0id/wcs2/blob/main/MANUAL.md#configure-multiaddonmanager). Restart the server and reconnect. Players normally receive the add-on when joining without subscribing manually.

## Troubleshooting

If menus work but players still use standard agents, check [model loading](Player-Models#check-model-loading). The HUD and models have separate readiness checks.

| Symptom | What to check |
| --- | --- |
| No menus or skill bar | Run `meta list`, `css_plugins list` and `mm_extra_addons` in the server console. Verify MultiAddonManager and WCS2 are loaded and the shared list contains the ID once. |
| Server reports ready but the client shows nothing | `wcs_hud_status` should report `panorama/layout/custom_game/wcs2_hud.xml`. This cannot confirm client rendering. Restart the client and reconnect. Workshop approval or cached files can delay updates. |
| Classic menus appeared unexpectedly | A detected layout, rendering or input failure can trigger fallback until reconnect or map change. A failed click listener registration requires a plugin reload. |
| Menus work but effects are missing | Check the shared mount and restart the server after changing it. Check personal effect quality and follow the [two-player test](Skill-Effects#two-player-test). |

## Custom races

Use `!skillpreview human_alliance` or `!orcpreview` for a 15-second preview with sample ranks and cooldowns. Live play uses actual ranks and timers. To test your own race, substitute its key.

The [race builder](Creating-Custom-Races) offers automatic icons and manual overrides such as `"icon": "flame"`. Custom races can use the existing artwork without a new Workshop upload.
