[← Back to All Races](Races)

# Flame Predator

> Hunting down his prey to kill it for the fun

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 300 |
| **Max Level** | 30 |
| **Skills** | 6 |
| **Categories** | Standard races, Knife races |
| **Innate Passives** | Spawns with **Knife** |
| **Allowed Weapons** | Knife, HE Grenade, Flashbang, Smoke Grenade, Molotov, Incendiary, Decoy Grenade, C4 |
| **Config Key** | `flame_predator` (`configs/races/flame_predator.json`) |

## Skills

### 1. Berserk (You will need it)

Gain +20-60% movement speed and +10-50 HP.

**Trigger:** On Spawn (Passive) · **Max Level:** 5

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Move speed change** | +20% | +30% | +40% | +50% | +60% |
| **Health change (HP)** | 10 | 20 | 30 | 40 | 50 |

### 2. Cloak of Invisibility

Become 10-52% invisible on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 5

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Invisibility** | 10% | 20% | 33% | 48% | 52% |

### 3. Levitation

Reduces your gravity by 30-70%.

**Trigger:** On Spawn (Passive) · **Max Level:** 5

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Gravity · subtract** | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 |

### 4. Claw Attack

5-15% chance on knife hit to drop enemy's primary.

**Trigger:** On Hit (Attacker) · **Max Level:** 5 · **Weapons:** Knife

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 5 | 8 | 10 | 13 | 15 |

- Forces enemy to drop their primary weapon

### 5. Burning Blade

Knife hits deal +8-35 bonus fire damage.

**Trigger:** On Hit (Attacker) · **Max Level:** 5 · **Weapons:** Knife · **Damage type** fire

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Bonus damage** | 8 | 16 | 21 | 28 | 35 |

### 6. Burning Inferno

50% chance on death to explode for 90-135 AoE dmg.

**Trigger:** On Death · **Max Level:** 5 · **Required Race Level:** 8 · **Damage type** fire

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 50 | 50 | 50 | 50 | 50 |
| **Area damage · damage** | 90 | 100 | 110 | 120 | 135 |

- Proc chance: **50%** (all levels)
- Radius: **255u**

---

← [Fat Guy](Fat-Guy) · [All Races](Races)

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/flame_predator.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview flame_predator` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
