[← Back to All Races](Races)

# Witch Doctor

> Diablo 3 inspired voodoo caster — toxic smoke clouds, chicken hex, spirit walk escape and a soul-harvesting ultimate

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 50 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `witch_doctor` (`configs/races/witch_doctor.json`) |

## Skills

### 1. Toxic Cloud

Smokes bloom into toxic clouds: 2-6 poison dmg/0.5s, 5-20% slow (130-200u). Smoke restocks every 14-7s.

**Trigger:** On Spawn (Passive) · **Max Level:** 8 · **Damage type** poison

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Poison smoke · damage** | 2 | 2.5 | 3 | 3.5 | 4 | 4.5 | 5 | 6 |
| **Poison smoke · radius (units)** | 130 | 140 | 150 | 160 | 170 | 180 | 190 | 200 |
| **Poison smoke · slow amount** | 0.05 | 0.07 | 0.09 | 0.11 | 0.13 | 0.15 | 0.17 | 0.2 |
| **Instant restock · interval (s)** | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 |

- Ticks every **0.5s** (cloud lasts up to **18s**)

### 2. Hex *(Ability)*

Aim at an enemy ('ability' bind): turn them into a knife-only chicken taking +10-30% damage for 1.2-2.6s.

**Trigger:** Ability (`ability` bind) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 24 | 22 | 21 | 19 | 18 | 16 | 15 | 14 |
| **Hex chicken · damage amp** | 1.1 | 1.13 | 1.16 | 1.19 | 1.22 | 1.25 | 1.28 | 1.3 |
| **Hex chicken · duration (s)** | 1.2 | 1.4 | 1.6 | 1.8 | 2.0 | 2.2 | 2.4 | 2.6 |
| **Hex chicken · range (units)** | 800 | 850 | 900 | 950 | 1000 | 1050 | 1100 | 1100 |

- Target is locked to knife only while hexed
- Requires line of sight

### 3. Spirit Walk

12-26% when hit: phase into the spirit realm for 1.2-2.4s with +20-45% speed and near-invisibility.

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 |
| **Cooldown (s)** | 20 | 19 | 18 | 17 | 16 | 15 | 13 | 12 |
| **Spirit walk · duration (s)** | 1.2 | 1.4 | 1.6 | 1.7 | 1.9 | 2.0 | 2.2 | 2.4 |
| **Spirit walk · speed multiplier** | 1.2 | 1.24 | 1.27 | 1.31 | 1.34 | 1.38 | 1.41 | 1.45 |

- Ends early if you attack

### 4. Soul Harvest (Ultimate)

Drain up to 3-5 nearby enemies (325-500u) for 8-20 dmg each; gain temp HP and +3-7% damage per soul for 5s.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** soul

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 30 | 29 | 27 | 26 | 24 | 23 | 21 | 20 |
| **Soul harvest · damage** | 8 | 10 | 11 | 13 | 15 | 16 | 18 | 20 |
| **Soul harvest · damage bonus per stack** | 0.03 | 0.04 | 0.04 | 0.05 | 0.05 | 0.06 | 0.06 | 0.07 |
| **Soul harvest · hp per stack** | 8 | 9 | 11 | 12 | 14 | 15 | 17 | 18 |
| **Soul harvest · max stacks** | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 5 |
| **Soul harvest · radius (units)** | 325 | 350 | 375 | 400 | 425 | 450 | 475 | 500 |

- Buff duration: **5s**
- Bonus speed per soul: **+3%**

---

← [Succubus Hunter](Succubus-Hunter) · [All Races](Races) · [Cryomancer](Cryomancer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/witch_doctor.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview witch_doctor` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
