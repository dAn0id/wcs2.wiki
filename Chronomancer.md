[← Back to All Races](Races)

# Chronomancer

> Time-bending caster — accelerates movement and fire rate, slows enemies on hit, locks foes in a stasis field, and rewinds through time.

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 65 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `chronomancer` (`configs/races/chronomancer.json`) |

## Skills

### 1. Temporal Haste

Accelerates your movement speed (+4-18%) and weapon fire rate (+4-18%) on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Move Speed** | +104% | +106% | +108% | +110% | +112% | +114% | +116% | +118% |
| **Fire Rate** | +4% | +6% | +8% | +10% | +12% | +14% | +16% | +18% |

### 2. Chrono Bullets

14-35% chance on hit to slow your target to 85-65% speed for 0.9-2.0s.

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 14% | 17% | 20% | 23% | 26% | 29% | 32% | 35% |
| **Move Speed** | +85% | +82% | +79% | +76% | +73% | +70% | +67% | +65% |
| **Speed Duration** | 0.9s | 1.05s | 1.2s | 1.35s | 1.5s | 1.65s | 1.8s | 2s |

### 3. Time Distortion (Ability)

AoE stasis field (200-340u): 0.8-1.5s freeze + 10-25 dmg (22-12s CD).

**Trigger:** Ability (`ability` bind) · **Max Level:** 8 · **Required Race Level:** 4

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 22s | 20.6s | 19.1s | 17.7s | 16.3s | 14.9s | 13.4s | 12s |
| **Freeze Radius** | 200u | 220u | 240u | 260u | 280u | 300u | 320u | 340u |
| **Freeze Duration** | 0.8s | 0.9s | 1s | 1.1s | 1.2s | 1.3s | 1.4s | 1.5s |
| **Nova Damage** | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 25 |

### 4. Temporal Rewind (Ultimate)

Rewind position and higher HP back 2.0-5.5s in time (26-14s CD).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 26s | 24.3s | 22.6s | 20.9s | 19.1s | 17.4s | 15.7s | 14s |
| **Rewind Time** | 2s | 2.5s | 3s | 3.5s | 4s | 4.5s | 5s | 5.5s |

---

← [Pyromancer](Pyromancer) · [All Races](Races) · [Cyclone Strike Monk](Cyclone-Strike-Monk) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/chronomancer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview chronomancer` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
