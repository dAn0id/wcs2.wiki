[← Back to All Races](Races)

# Orcish Horde

> Fighting for survival in their adopted world

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | Spawns with **HE Grenade** |
| **Config Key** | `orcish_horde` (`configs/races/orcish_horde.json`) |

## Skills

### 1. Critical strike

10% chance on hit for 5-8 to 20-25 bonus dmg.

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Bonus Damage** | 5–8 | 8–11 | 11–14 | 14–17 | 17–20 | 19–22 | 20–23 | 20–25 |

- Proc chance: **10%** (all levels)

### 2. Critical grenade

HE grenades deal +10-20 to 45-55 extra damage.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Weapons:** HE Grenade

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Bonus Damage** | 10–20 | 15–25 | 20–30 | 25–35 | 30–40 | 35–45 | 40–50 | 45–55 |

### 3. Reincarnation

15-35% chance to respawn where you died.

**Trigger:** On Death · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 15% | 20% | 24% | 27% | 30% | 32% | 34% | 35% |

- Respawns you in the same round after death

### 4. Chain lightning *(Ultimate)*

Chain lightning zaps 2-4 enemies (450-800u range, 280-420u jump) for 38 dmg (-15% per jump).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Max Bounces** | 2 | 2 | 2 | 3 | 3 | 3 | 4 | 4 |
| **Bounce Radius** | 280u | 300u | 320u | 340u | 360u | 380u | 400u | 420u |

- Cooldown: **15s**

---

← [Night Elf](Night-Elf) · [All Races](Races) · [Shadow Hunter](Shadow-Hunter) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/orcish_horde.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview orcish_horde` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
