[← Back to All Races](Races)

# Field Medic

> Resilient combat support — bonus health and armor, timed self-dressing heal, reactive sprint under fire, and a Mass Resurrection ultimate.

## Overview

**[Workshop model](Player-Models#models-by-race)** · Metro Cop with red T and blue CT accents.

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 50 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `field_medic` (`configs/races/field_medic.json`) |

## Skills

### 1. Triage

Grants +5-25 bonus HP (cap 125) and +0-35 bonus armor (cap 135, no helmet) on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Health change (HP)** | 5 | 8 | 11 | 14 | 17 | 20 | 23 | 25 |
| **Armor change** | 0 | 5 | 10 | 15 | 20 | 25 | 30 | 35 |

- Max HP cap: **125 HP**

### 2. Field Dressing (Ability)

Self-heal 2-6 HP/s for 4-8s (8-48 total HP, 30-16s CD).

**Trigger:** Ability (`ability` bind) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 30.0 | 28.0 | 26.0 | 24.0 | 22.0 | 20.0 | 18.0 | 16.0 |
| **HP per tick** | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 6 |
| **Regen · duration (s)** | 4.0 | 4.0 | 5.0 | 5.0 | 6.0 | 6.0 | 7.0 | 8.0 |

- Ticks every **1s**

### 3. Combat Medic

10-24% chance when hit to sprint at +15-35% speed for 2.0-3.5s (20-12s CD).

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 |
| **Cooldown (s)** | 20.0 | 18.9 | 17.7 | 16.6 | 15.4 | 14.3 | 13.1 | 12.0 |
| **Move speed change** | +15% | +18% | +21% | +24% | +27% | +30% | +33% | +35% |
| **Speed · duration (s)** | 2.0 | 2.2 | 2.4 | 2.6 | 2.8 | 3.0 | 3.2 | 3.5 |

### 4. Mass Resurrection (Ultimate)

Revives 1-3 dead teammates at spawn with 40-75 HP (90-55s CD; disabled in FFA).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 90.0 | 85.0 | 80.0 | 75.0 | 70.0 | 65.0 | 60.0 | 55.0 |
| **Revive teammate · count** | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 3 |
| **Revive teammate · health** | 40 | 45 | 50 | 55 | 60 | 65 | 70 | 75 |

---

← [Barbarian](Barbarian) · [All Races](Races) · [Succubus Hunter](Succubus-Hunter) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/field_medic.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview field_medic` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
