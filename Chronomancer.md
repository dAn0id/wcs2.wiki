[← Back to All Races](Races)

# Chronomancer

> Time-bending caster — accelerates movement and fire rate, slows enemies on hit, locks foes in a stasis field, and rewinds through time.

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 65 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `chronomancer` (`configs/races/chronomancer.json`) |

## Skills

### 1. Temporal Haste

Accelerates your movement speed (+4-18%) and weapon fire rate (+4-18%) on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Move speed change** | +4% | +6% | +8% | +10% | +12% | +14% | +16% | +18% |
| **Attack speed · multiplier** | 1.04 | 1.06 | 1.08 | 1.1 | 1.12 | 1.14 | 1.16 | 1.18 |

### 2. Chrono Bullets

14-35% chance on hit to slow your target to 85-65% speed for 0.9-2.0s.

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 14 | 17 | 20 | 23 | 26 | 29 | 32 | 35 |
| **Move speed change** | -15% | -18% | -21% | -24% | -27% | -30% | -33% | -35% |
| **Speed · duration (s)** | 0.9 | 1.05 | 1.2 | 1.35 | 1.5 | 1.65 | 1.8 | 2.0 |

### 3. Time Distortion (Ability)

AoE stasis field (200-340u): 0.8-1.5s freeze + 10-25 dmg (22-12s CD).

**Trigger:** Ability (`ability` bind) · **Max Level:** 8 · **Required Race Level:** 4 · **Damage type** ice

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 22.0 | 20.6 | 19.1 | 17.7 | 16.3 | 14.9 | 13.4 | 12.0 |
| **Area freeze · radius (units)** | 200 | 220 | 240 | 260 | 280 | 300 | 320 | 340 |
| **Area freeze · duration (s)** | 0.8 | 0.9 | 1.0 | 1.1 | 1.2 | 1.3 | 1.4 | 1.5 |
| **Area freeze · damage** | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 25 |

### 4. Temporal Rewind (Ultimate)

Rewind position and higher HP back 2.0-5.5s in time (26-14s CD).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 26.0 | 24.3 | 22.6 | 20.9 | 19.1 | 17.4 | 15.7 | 14.0 |
| **Rewind · seconds** | 2.0 | 2.5 | 3.0 | 3.5 | 4.0 | 4.5 | 5.0 | 5.5 |

---

← [Pyromancer](Pyromancer) · [All Races](Races) · [Cyclone Strike Monk](Cyclone-Strike-Monk) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/chronomancer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview chronomancer` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
