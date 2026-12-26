# WCS2 for Counter-Strike 2

Choose a race, spend skill points and carry your progress across matches. WCS2 includes **21 races, 88 skills and 27 shop items** for Linux x64 dedicated servers.

**[Official website](https://wcs2.org/)** · [Install WCS2](Metamod-Installer) · [SSH](SSH-Setup) · [Upgrade WCS2](Upgrading-to-3.0) · [Release files](https://github.com/dAn0id/wcs2/releases/latest) · [Screenshots](Screenshots)

<p align="center">
  <a href="https://youtu.be/yRFQyK-6vAw"><img width="640" src="https://i.ytimg.com/vi/yRFQyK-6vAw/maxresdefault.jpg" alt="Watch the official WCS2 gameplay teaser on YouTube"></a><br>
  <a href="https://youtu.be/yRFQyK-6vAw"><strong>▶ Watch the official gameplay teaser on YouTube</strong></a>
</p>

## Play

<p>
  <a href="https://github.com/dAn0id/wcs2/wiki/Skill-Effects"><img width="32%" src="https://raw.githubusercontent.com/dAn0id/wcs2/main/assets/screenshots/previews/teleport.webp" alt="Human Alliance teleport"></a>
  <a href="https://github.com/dAn0id/wcs2/wiki/Panorama-HUD-and-Menus"><img width="32%" src="https://raw.githubusercontent.com/dAn0id/wcs2/main/assets/screenshots/previews/spend-skills.webp" alt="Spend skill points"></a>
  <a href="https://github.com/dAn0id/wcs2/wiki/Screenshots"><img width="32%" src="https://raw.githubusercontent.com/dAn0id/wcs2/main/assets/screenshots/previews/spiked-carapace.webp" alt="Spiked Carapace in action"></a>
</p>

| I want to… | Start here |
| --- | --- |
| Pick a race | Open `!wcs` or `!changerace` and compare the [standard races](Races). |
| Spend points or move the skill bar | Open `!spendskills` or `!settings`. See [Panorama menus and controls](Panorama-HUD-and-Menus). |
| Adjust sound or visual effects | Set your [effect quality and volume](Skill-Effects) in `!settings`. |
| Spend CS2 cash | Browse [shop items and prices](Shop-Items) with `!shop`. Purchases unlock after warmup. |

## Run a server

**[List your server on wcs2.org](Configuration-Guide#community-server-listing)** — Keep telemetry enabled (the default) so players can find your public server in the community server list.

- **New installation** — Use the [recommended Metamod installer](Metamod-Installer). **Server console access is required.** The [SSH wizard](SSH-Setup) and [manual setup](https://github.com/dAn0id/wcs2/blob/main/MANUAL.md) remain available.
- **Existing installation** — [Back up and upgrade](Upgrading-to-3.0) before changing versions. Check the [Workshop mount](Panorama-HUD-and-Menus#server-setup) if menus or particles are missing.
- **Player models** — [See the six models and their team colors](Player-Models), change race assignments or [diagnose a missing model](Player-Models#map-change-or-restart).
- **Administration** — Open `!wcsadmin` and use the [configuration and command reference](Configuration-Guide). See [native tracing diagnostics](Troubleshooting-Native-Tracing) for movement and collision issues.

## Create and develop

[Create a custom race](Creating-Custom-Races) · [Skill primitives](Skill-Primitives-Reference) · [Custom handlers](Custom-Handlers-Reference) · [Build from source](Building-from-Source)

WCS2 began as a port of [ThaPwned's Warcraft:Source](https://github.com/ThaPwned/WCS). Today it is developed independently on CounterStrikeSharp.

[Source code](https://github.com/dAn0id/wcs2) · [Changelog](https://github.com/dAn0id/wcs2/blob/main/CHANGELOG.md) · [Workshop add-on](https://steamcommunity.com/sharedfiles/filedetails/?id=3861001356)
