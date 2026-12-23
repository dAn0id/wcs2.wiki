[← Back to All Races](Races)

# Trickster

> Elusive illusionist — blinks to thrown decoys, steps behind targets on hit, fades into mirage stealth, and swaps places while locking onto the victim.

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 75 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `trickster` (`configs/races/trickster.json`) |

## Skills

### 1. Decoy Blink (Ability)

Equips a Decoy Grenade and teleports you where it lands (900-2000u, 24-14s CD).

**Trigger:** Ability (`ability` bind) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 24s | 22.6s | 21.1s | 19.7s | 18.3s | 16.9s | 15.4s | 14s |
| **Max Teleport Distance** | 900u | 1050u | 1200u | 1350u | 1500u | 1650u | 1825u | 2000u |

- Grants **Decoy Grenade**
- Triggers when decoy **lands**

### 2. Shadow Step

8-22% chance on hit to step behind your aimed target (500-1050u, LOS required).

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 8% | 10% | 12% | 14% | 16% | 18% | 20% | 22% |
| **Max Step Range** | 500u | 575u | 650u | 725u | 800u | 875u | 950u | 1050u |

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
| **Cooldown** | 26s | 24s | 22s | 20s | 18s | 16s | 14s | 12s |
| **Swap Range** | 750u | 850u | 950u | 1050u | 1150u | 1250u | 1350u | 1450u |

- Turns you to face the swapped enemy immediately

---

← [Cyclone Strike Monk](Cyclone-Strike-Monk) · [All Races](Races) · [Archon Sorcerer](Archon-Sorcerer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/trickster.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview trickster` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
