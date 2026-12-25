[← Back to All Races](Races)

# Blood Mage

> A blood mage filled with magical powers

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 30 |
| **Max Level** | 30 |
| **Skills** | 5 |
| **Categories** | Standard races |
| **Config Key** | `blood_mage` (`configs/races/blood_mage.json`) |

## Skills

### 1. Phoenix

15-90% chance to revive the first fallen teammate.

**Trigger:** On Spawn (Passive) · **Max Level:** 6

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 15 | 30 | 45 | 60 | 75 | 90 |

- Custom handler: revives fallen teammates (up to level-scaled count) at your location or spawn.

### 2. Banish

10% chance on hit to blind/distort enemy for 1-3s.

**Trigger:** On Hit (Attacker) · **Max Level:** 6

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 10 | 10 | 10 | 10 | 10 | 10 |
| **Fade · duration (s)** | 1.0 | 1.4 | 1.8 | 2.2 | 2.6 | 3.0 |

- Proc chance: **10%** (all levels)

### 3. Siphon mana

8% chance on hit to steal $50-$175 from enemies.

**Trigger:** On Hit (Attacker) · **Max Level:** 6

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 8 | 8 | 8 | 8 | 8 | 8 |
| **Steal cash · amount** | 50 | 75 | 100 | 125 | 150 | 175 |

- Proc chance: **8%** (all levels)

### 4. Flame strike

5-15% chance on hit to ignite enemy for 3s.

**Trigger:** On Hit (Attacker) · **Max Level:** 6 · **Damage type** fire

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 5 | 7 | 9 | 11 | 13 | 15 |

### 5. Curing ritual *(Ultimate)*

Spend $100 to heal 15-25 HP (usable <= 175 HP).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 6 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 15 | 14 | 13 | 12 | 11 | 10 |
| **Cash to health · amount** | 15 | 17 | 19 | 21 | 23 | 25 |

---

← [Undead Scourge](Undead-Scourge) · [All Races](Races) · [Crypt Lord](Crypt-Lord) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/blood_mage.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview blood_mage` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
