[← Back to All Races](Races)

# Archmage Proudmoore

> A powerful archmage of the Proudmoore family

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 24 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `archmage_proudmoore` (`configs/races/archmage_proudmoore.json`) |

## Skills

### 1. Earthquake

2-10% chance on hit to shake the enemy's view.

**Trigger:** On Hit (Attacker) · **Max Level:** 6

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 2 | 4 | 6 | 8 | 9 | 10 |

### 2. Broom of velocity

Grants 10-35% faster movement & fly speed.

**Trigger:** On Spawn (Passive) · **Max Level:** 6

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Move speed change** | +10% | +15% | +20% | +25% | +30% | +35% |

### 3. Weapon of the sorcerer

30-60% chance on spawn for Deagle + M4A1-S.

**Trigger:** On Spawn (Passive) · **Max Level:** 6

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 30 | 40 | 45 | 50 | 55 | 60 |

### 4. Lift off *(Ultimate)*

Toggle flight and gain +5-20 HP while flying.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 6 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 6 | 5 | 4 | 3 | 2 | 1 |
| **Health · bonus hp** | 5 | 9 | 12 | 15 | 18 | 20 |

- Custom handler: lifts the Archmage upward into the air with controlled float velocity.

---

[All Races](Races) · [Human Alliance](Human-Alliance) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/archmage_proudmoore.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview archmage_proudmoore` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
