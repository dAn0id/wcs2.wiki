[← Back to All Races](Races)

# Pyromancer

> Master of fire — immune to burn damage (including own fire), explosive throwables, burning bullets, and targeted fire blasts

## Overview

**[Workshop model](Player-Models#models-by-race)** · Pyromancer with red T and blue CT accents.

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 60 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **Burn & Fire Immunity** |
| **Config Key** | `pyromancer` (`configs/races/pyromancer.json`) |

## Skills

### 1. Explosive Throwables

Molotovs/Incendiaries blast for 35-70 AoE (140-280u).

**Trigger:** On Spawn (Passive) · **Max Level:** 8 · **Damage type** explosion

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Explosive molotov · damage** | 35 | 40 | 45 | 50 | 55 | 60 | 65 | 70 |
| **Explosive molotov · radius (units)** | 140 | 160 | 180 | 200 | 220 | 240 | 260 | 280 |

### 2. Restock Throwables

Auto-restocks your Molotov every 10-3s.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Instant restock · interval (s)** | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 |

### 3. Ignite Enemies

18-46% on hit: burn enemy 2-5.5s (2-9 dmg/tick).

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** fire

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 18 | 22 | 26 | 30 | 34 | 38 | 42 | 46 |
| **Burn · duration (s)** | 2.0 | 2.5 | 3.0 | 3.5 | 4.0 | 4.5 | 5.0 | 5.5 |
| **Burn · damage per tick** | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |

### 4. Solar Detonation (Ultimate)

Blast enemy under crosshair: 35-70 AoE dmg (160-300u).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** explosion

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 20 | 18 | 16 | 14 | 12 | 10 | 8 | 6 |
| **Aim explosion · damage** | 35 | 40 | 45 | 50 | 55 | 60 | 65 | 70 |
| **Aim explosion · radius (units)** | 160 | 180 | 200 | 220 | 240 | 260 | 280 | 300 |

---

← [Cryomancer](Cryomancer) · [All Races](Races) · [Chronomancer](Chronomancer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/pyromancer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview pyromancer` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
