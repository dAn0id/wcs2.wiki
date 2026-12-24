[← Back to All Races](Races)

# Cyclone Strike Monk

> Agile martial artist (+20% speed, silent steps) — Exploding Palm, Dashing Strike, Blinding Flash & Cyclone Strike

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 70 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **+20% Movement Speed**, **Silent Footsteps** |
| **Config Key** | `cyclone_strike_monk` (`configs/races/cyclone_strike_monk.json`) |

## Skills

### 1. Exploding Palm

On kill: victim explodes for 25-65 AoE dmg (220u).

**Trigger:** On Kill · **Max Level:** 8 · **Damage type** explosion

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Area damage · damage** | 25 | 30 | 36 | 42 | 48 | 54 | 60 | 65 |

- Radius: **220u**

### 2. Dashing Strike

Double-jump air dash (650-950 force, 5-2s CD).

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Air dash · force** | 650 | 700 | 750 | 800 | 840 | 880 | 920 | 950 |
| **Air dash · cooldown (s)** | 5.0 | 4.6 | 4.2 | 3.8 | 3.4 | 2.9 | 2.5 | 2.0 |

### 3. Blinding Flash

14-42% when hit: blind attacker 0.9-2.0s (6-2.5s CD).

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 14 | 18 | 22 | 26 | 30 | 34 | 38 | 42 |
| **Cooldown (s)** | 6.0 | 5.5 | 5.0 | 4.5 | 4.0 | 3.5 | 3.0 | 2.5 |
| **Fade · duration (s)** | 0.9 | 1.05 | 1.2 | 1.35 | 1.5 | 1.65 | 1.8 | 2.0 |

### 4. Cyclone Strike (Ultimate)

Pull enemies in 400u at crosshair (0.5-2s vortex).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** physical

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 20.0 | 18.5 | 17.0 | 15.5 | 14.0 | 12.5 | 11.0 | 10.0 |
| **Vortex · force** | 450 | 495 | 540 | 585 | 625 | 665 | 710 | 750 |
| **Vortex · duration (s)** | 0.5 | 0.75 | 1.0 | 1.25 | 1.45 | 1.65 | 1.85 | 2.0 |
| **Vortex · damage** | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 |

- Pull radius: **400u**

---

← [Chronomancer](Chronomancer) · [All Races](Races) · [Trickster](Trickster) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.5.0/src/WCS2/configs/races/cyclone_strike_monk.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview cyclone_strike_monk` to preview this bar for 15 seconds. Values shown are the WCS2 3.5.0 defaults. Servers can customize them.
