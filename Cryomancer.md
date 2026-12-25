[← Back to All Races](Races)

# Cryomancer

> Master of frost — immune to freeze effects, chilling bullets, frost armor, permafrost slow aura, and Frost Nova

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 60 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **Freeze Immunity** |
| **Config Key** | `cryomancer` (`configs/races/cryomancer.json`) |

## Skills

### 1. Chilling Bullets

18-46% on hit: slow enemy to 0.78-0.50x (1.5-2.9s).

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 18 | 22 | 26 | 30 | 34 | 38 | 42 | 46 |
| **Move speed change** | -22% | -26% | -30% | -34% | -38% | -42% | -46% | -50% |
| **Speed · duration (s)** | 1.5 | 1.7 | 1.9 | 2.1 | 2.3 | 2.5 | 2.7 | 2.9 |

### 2. Frost Armor

Absorb 10-50% damage, reflect 1-5 to 20-30 cold dmg.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Damage absorbed** | 10% | 16% | 22% | 28% | 34% | 40% | 45% | 50% |
| **Damage absorb · mirror min** | 1 | 2 | 2 | 3 | 3 | 4 | 4 | 5 |
| **Damage absorb · mirror max** | 20 | 21 | 23 | 24 | 26 | 27 | 29 | 30 |

### 3. Permafrost Aura

Aura (180-360u) slows nearby enemies to 0.85-0.60x.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Aura · radius (units)** | 180 | 205 | 230 | 255 | 280 | 305 | 330 | 360 |
| **Aura speed multiplier** | 0.85 | 0.82 | 0.78 | 0.75 | 0.71 | 0.68 | 0.64 | 0.6 |

### 4. Frost Nova (Ultimate)

AoE (220-350u): 1.0-2.0s freeze + 20-45 dmg (18-10s CD).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** ice

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 18.0 | 16.9 | 15.7 | 14.6 | 13.4 | 12.3 | 11.1 | 10.0 |
| **Area freeze · radius (units)** | 220 | 239 | 257 | 276 | 294 | 313 | 331 | 350 |
| **Area freeze · duration (s)** | 1.0 | 1.14 | 1.29 | 1.43 | 1.57 | 1.71 | 1.86 | 2.0 |
| **Area freeze · damage** | 20 | 24 | 27 | 31 | 34 | 38 | 41 | 45 |

---

← [Witch Doctor](Witch-Doctor) · [All Races](Races) · [Pyromancer](Pyromancer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/cryomancer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview cryomancer` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
