[← Back to All Races](Races)

# Cyclone Strike Monk

> Agile martial artist (+20% speed, silent steps) — Exploding Palm, Dashing Strike, Blinding Flash & Cyclone Strike

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 70 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **+20% Movement Speed**, **Silent Footsteps** |
| **Config Key** | `cyclone_strike_monk` (`configs/races/cyclone_strike_monk.json`) |

## Skills

### 1. Exploding Palm

On kill: victim explodes for 25-65 AoE dmg (220u).

**Trigger:** On Kill · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **AoE Damage** | 25 | 30 | 36 | 42 | 48 | 54 | 60 | 65 |

- Radius: **220u**

### 2. Dashing Strike

Double-jump air dash (650-950 force, 5-2s CD).

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Force** | 650 | 700 | 750 | 800 | 840 | 880 | 920 | 950 |
| **Cooldown** | 5 | 4.6 | 4.2 | 3.8 | 3.4 | 2.9 | 2.5 | 2 |

### 3. Blinding Flash

14-42% when hit: blind attacker 0.9-2.0s (6-2.5s CD).

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 14% | 18% | 22% | 26% | 30% | 34% | 38% | 42% |
| **Cooldown** | 6s | 5.5s | 5s | 4.5s | 4s | 3.5s | 3s | 2.5s |
| **Duration** | 0.9 | 1.05 | 1.2 | 1.35 | 1.5 | 1.65 | 1.8 | 2 |

### 4. Cyclone Strike (Ultimate)

Pull enemies in 400u at crosshair (0.5-2s vortex).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 20s | 18.5s | 17s | 15.5s | 14s | 12.5s | 11s | 10s |
| **Pull Damage** | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 |

- Pull radius: **400u**

---

← [Chronomancer](Chronomancer) · [All Races](Races) · [Trickster](Trickster) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/cyclone_strike_monk.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview cyclone_strike_monk` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
