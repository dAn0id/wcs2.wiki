[← Back to All Races](Races)

# Human Alliance

> A human from the alliance stronghold Stormwind

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 1200 (skill cap: 32) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `human_alliance` (`configs/races/human_alliance.json`) |

## Skills

### 1. Invisibility

Become 10-45% invisible on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Invisibility** | 10% | 15% | 20% | 25% | 30% | 35% | 40% | 45% |

### 2. Devotion aura

Gain +15-50 bonus health on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Bonus HP** | +15 HP | +20 HP | +25 HP | +30 HP | +35 HP | +40 HP | +45 HP | +50 HP |

### 3. Bash

5-15% chance on hit to freeze enemy for 1s.

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 5% | 7% | 9% | 11% | 12% | 13% | 14% | 15% |

- Freeze duration: **1s**

### 4. Teleport *(Ultimate)*

Teleport to your crosshair (6-2.5s cooldown).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 6s | 5.5s | 5s | 4.5s | 4s | 3.5s | 3s | 2.5s |
| **Max Range** | 2000u | 2200u | 2500u | 3000u | 3500u | 4000u | 4500u | 5000u |

- Collision-safe Source 2 hull-traced teleport

## Human Rift

Teleport shows a flash at the departure point and a portal with sparks at the destination. Root admins can preview both with `!rifttest teleport`. See [gameplay screenshots](Screenshots#gameplay).

For custom races, merge the following fields into the `teleport` action's `params` object. Keep existing range and cooldown settings.

```json
{
  "mode": "safe",
  "effect_preset": "human_rift",
  "sound": "Player.GhostKnifeSwish"
}
```

The original `human_alliance` / `teleport` combination selects the preset automatically in safe mode if the field is missing. This also covers preserved race files from older installations.

---

← [Archmage Proudmoore](Archmage-Proudmoore) · [All Races](Races) · [Night Elf](Night-Elf) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/human_alliance.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview human_alliance` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
