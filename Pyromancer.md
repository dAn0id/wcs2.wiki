[← Back to All Races](Races)

# Pyromancer

> Master of fire — immune to burn damage (including own fire), explosive throwables, burning bullets, and targeted fire blasts

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 60 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **Burn & Fire Immunity** |
| **Config Key** | `pyromancer` (`configs/races/pyromancer.json`) |

## Skills

### 1. Explosive Throwables

Molotovs/Incendiaries blast for 35-70 AoE (140-280u).

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Explosion Damage** | 35 | 40 | 45 | 50 | 55 | 60 | 65 | 70 |
| **Blast Radius** | 140u | 160u | 180u | 200u | 220u | 240u | 260u | 280u |

### 2. Restock Throwables

Auto-restocks your Molotov every 10-3s.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Molotov Restock** | Every 10s | Every 9s | Every 8s | Every 7s | Every 6s | Every 5s | Every 4s | Every 3s |

### 3. Ignite Enemies

18-46% on hit: burn enemy 2-5.5s (2-9 dmg/tick).

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 18% | 22% | 26% | 30% | 34% | 38% | 42% | 46% |
| **Duration** | 2 | 2.5 | 3 | 3.5 | 4 | 4.5 | 5 | 5.5 |
| **Damage Per Tick** | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |

### 4. Solar Detonation (Ultimate)

Blast enemy under crosshair: 35-70 AoE dmg (160-300u).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 20s | 18s | 16s | 14s | 12s | 10s | 8s | 6s |
| **Damage** | 35 | 40 | 45 | 50 | 55 | 60 | 65 | 70 |
| **Radius** | 160 | 180 | 200 | 220 | 240 | 260 | 280 | 300 |

---

← [Cryomancer](Cryomancer) · [All Races](Races) · [Chronomancer](Chronomancer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/pyromancer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview pyromancer` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
