[← Back to All Races](Races)

# Orcish Horde

> Fighting for survival in their adopted world

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | Spawns with **HE Grenade** |
| **Config Key** | `orcish_horde` (`configs/races/orcish_horde.json`) |

## Skills

### 1. Critical strike

10% chance on hit for 5-8 to 20-25 bonus dmg.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** critical

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| **Bonus damage · min damage** | 5 | 8 | 11 | 14 | 17 | 19 | 20 | 20 |
| **Bonus damage · max damage** | 8 | 11 | 14 | 17 | 20 | 22 | 23 | 25 |

- Proc chance: **10%** (all levels)

### 2. Critical grenade

HE grenades deal +10-20 to 45-55 extra damage.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Weapons:** HE Grenade · **Damage type** explosion

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Bonus damage · min damage** | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 |
| **Bonus damage · max damage** | 20 | 25 | 30 | 35 | 40 | 45 | 50 | 55 |

### 3. Reincarnation

15-35% chance to respawn where you died.

**Trigger:** On Death · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 15 | 20 | 24 | 27 | 30 | 32 | 34 | 35 |

- Respawns you in the same round after death

### 4. Chain lightning *(Ultimate)*

Chain lightning zaps 2-4 enemies (450-800u range, 280-420u jump) for 38 dmg (-15% per jump).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** lightning

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 15 | 15 | 15 | 15 | 15 | 15 | 15 | 15 |
| **Chain lightning · range (units)** | 450 | 500 | 550 | 600 | 650 | 700 | 750 | 800 |
| **Chain lightning · jump radius (units)** | 280 | 300 | 320 | 340 | 360 | 380 | 400 | 420 |
| **Chain lightning · max jumps** | 2 | 2 | 2 | 3 | 3 | 3 | 4 | 4 |

- Cooldown: **15s**

---

← [Night Elf](Night-Elf) · [All Races](Races) · [Shadow Hunter](Shadow-Hunter) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.5.0/src/WCS2/configs/races/orcish_horde.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview orcish_horde` to preview this bar for 15 seconds. Values shown are the WCS2 3.5.0 defaults. Servers can customize them.
