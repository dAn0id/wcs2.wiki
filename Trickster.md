[← Back to All Races](Races)

# Trickster

> Elusive illusionist — blinks to thrown decoys, steps behind targets on hit, fades into mirage stealth, and swaps places while locking onto the victim.

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 75 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `trickster` (`configs/races/trickster.json`) |

## Skills

### 1. Decoy Blink (Ability)

Equips a Decoy Grenade and teleports you where it lands (900-2000u, 24-14s CD).

**Trigger:** Ability (`ability` bind) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 24.0 | 22.6 | 21.1 | 19.7 | 18.3 | 16.9 | 15.4 | 14.0 |
| **Decoy teleport · max distance (units)** | 900 | 1050 | 1200 | 1350 | 1500 | 1650 | 1825 | 2000 |
| **Decoy teleport · duration (s)** | 10.0 | 10.5 | 11.0 | 11.5 | 12.0 | 12.5 | 13.0 | 14.0 |

- Grants **Decoy Grenade**
- Triggers when decoy **lands**

### 2. Shadow Step

8-22% chance on hit to step behind your aimed target (500-1050u, LOS required).

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 |
| **Shadow step · max distance (units)** | 500 | 575 | 650 | 725 | 800 | 875 | 950 | 1050 |

- Teleports behind the target enemy

### 3. Mirage Veil

Cloaks you in partial stealth on spawn (alpha 230-125).

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Invisibility** | 10% | 16% | 22% | 27% | 33% | 39% | 45% | 51% |

### 4. Position Swap (Ultimate)

Swap places with the enemy in your crosshair (750-1450u, 26-12s CD) and face them immediately.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 26.0 | 24.0 | 22.0 | 20.0 | 18.0 | 16.0 | 14.0 | 12.0 |
| **Swap position · range (units)** | 750 | 850 | 950 | 1050 | 1150 | 1250 | 1350 | 1450 |

- Turns you to face the swapped enemy immediately

---

← [Cyclone Strike Monk](Cyclone-Strike-Monk) · [All Races](Races) · [Archon Sorcerer](Archon-Sorcerer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.5.0/src/WCS2/configs/races/trickster.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview trickster` to preview this bar for 15 seconds. Values shown are the WCS2 3.5.0 defaults. Servers can customize them.
