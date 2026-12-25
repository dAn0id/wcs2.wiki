[← Back to All Races](Races)

# Night Elf

> An elf descendant from Teldrassil

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `night_elves` (`configs/races/night_elves.json`) |

## Skills

### 1. Evasion

5-20% chance to evade incoming attacks.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Evasion · chance (%)** | 5 | 7 | 9 | 12 | 15 | 17 | 19 | 20 |

### 2. Thorns aura

1-8% chance to reflect 5-8 to 12-15 dmg on hit.

**Trigger:** When Hit (Victim) · **Max Level:** 8 · **Damage type** reflection

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| **Reflect damage · min damage** | 5 | 6 | 7 | 9 | 9 | 11 | 11 | 12 |
| **Reflect damage · max damage** | 8 | 9 | 10 | 12 | 13 | 13 | 14 | 15 |

### 3. Trueshot aura

5-15% chance to deal 5-8 to 18-21 extra dmg.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** critical

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 5 | 7 | 9 | 11 | 12 | 13 | 14 | 15 |
| **Bonus damage · min damage** | 5 | 7 | 11 | 12 | 13 | 15 | 17 | 18 |
| **Bonus damage · max damage** | 8 | 11 | 14 | 15 | 16 | 18 | 20 | 21 |

### 4. Entangling roots *(Ultimate)*

Freeze enemies within 225-400u for 2-3 seconds.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** roots

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 30 | 30 | 30 | 30 | 30 | 30 | 30 | 30 |
| **Area freeze · radius (units)** | 225 | 250 | 275 | 300 | 325 | 350 | 375 | 400 |
| **Area freeze · duration (s)** | 2.0 | 2.2 | 2.35 | 2.5 | 2.6 | 2.75 | 2.9 | 3.0 |

- Cooldown: **30s**

---

← [Human Alliance](Human-Alliance) · [All Races](Races) · [Orcish Horde](Orcish-Horde) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/night_elves.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview night_elves` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
