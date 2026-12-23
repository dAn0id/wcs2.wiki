[← Back to All Races](Races)

# Cryomancer

> Master of frost — immune to freeze effects, chilling bullets, frost armor, permafrost slow aura, and Frost Nova

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 60 |
| **Max Level** | 32 (uncapped) |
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
| **Proc Chance** | 18% | 22% | 26% | 30% | 34% | 38% | 42% | 46% |
| **Move Speed** | -22% | -26% | -30% | -34% | -38% | -42% | -46% | -50% |
| **Speed Duration** | 1.5s | 1.7s | 1.9s | 2.1s | 2.3s | 2.5s | 2.7s | 2.9s |

### 2. Frost Armor

Absorb 10-50% damage, reflect 1-5 to 20-30 cold dmg.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Damage Reduction** | 10% | 16% | 22% | 28% | 34% | 40% | 45% | 50% |
| **Mirror Reflect** | 1–20 | 2–21 | 2–23 | 3–24 | 3–26 | 4–27 | 4–29 | 5–30 |

### 3. Permafrost Aura

Aura (180-360u) slows nearby enemies to 0.85-0.60x.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Aura Radius** | 180u | 205u | 230u | 255u | 280u | 305u | 330u | 360u |

### 4. Frost Nova (Ultimate)

AoE (220-350u): 1.0-2.0s freeze + 20-45 dmg (18-10s CD).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 18s | 16.9s | 15.7s | 14.6s | 13.4s | 12.3s | 11.1s | 10s |
| **Freeze Radius** | 220u | 239u | 257u | 276u | 294u | 313u | 331u | 350u |
| **Freeze Duration** | 1s | 1.14s | 1.29s | 1.43s | 1.57s | 1.71s | 1.86s | 2s |
| **Nova Damage** | 20 | 24 | 27 | 31 | 34 | 38 | 41 | 45 |

---

← [Witch Doctor](Witch-Doctor) · [All Races](Races) · [Pyromancer](Pyromancer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/cryomancer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview cryomancer` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
