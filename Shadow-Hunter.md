[← Back to All Races](Races)

# Shadow Hunter

> Will not rest until his prey has fallen

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 20 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `shadow_hunter` (`configs/races/shadow_hunter.json`) |

## Skills

### 1. Healing Wave

Heal yourself & allies within 250u (up to 175 HP).

**Trigger:** On Spawn (Passive) · **Max Level:** 5

- Team aura radius: **250u**

### 2. Hex

10% on hit: slow enemy to 85-65% for 1-3s.

**Trigger:** On Hit (Attacker) · **Max Level:** 5

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Move Speed** | +85% | +80% | +75% | +70% | +65% |
| **Speed Duration** | 1s | 1.5s | 2s | 2.5s | 3s |

- Proc chance: **10%** (all levels)

### 3. Serpent ward *(Ability)*

Place up to 3 wards: 10-20 DPS + slow ('ability' bind).

**Trigger:** Ability (`ability` bind) · **Max Level:** 5

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 6s | 5s | 4s | 3s | 2s |
| **Duration** | 10 | 12 | 13 | 14 | 15 |
| **Damage** | 10 | 13 | 16 | 18 | 20 |
| **Radius** | 150 | 155 | 160 | 165 | 175 |

- Custom handler: places a stationary Serpent Ward beam trap that damages nearby enemies.

### 4. Big bad voodoo *(Ultimate)*

75% chance to dodge all attacks for 1-3s.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 5 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 30s | 28s | 27s | 26s | 25s |

---

← [Orcish Horde](Orcish-Horde) · [All Races](Races) · [Undead Scourge](Undead-Scourge) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/shadow_hunter.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview shadow_hunter` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
