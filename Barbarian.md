[← Back to All Races](Races)

# Barbarian

> Towering frontline juggernaut (1.2x scale, fall immunity) — Tough as Nails, Frenzy, Nerves of Steel & Ignore Pain

## Overview

**[Workshop model](Player-Models#models-by-race)** · Barbarian with red T and blue CT accents.

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 40 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **1.2x Player Model Scale**, **Fall Damage Immunity** |
| **Config Key** | `barbarian` (`configs/races/barbarian.json`) |

## Skills

### 1. Tough as Nails

+20-75 bonus HP & 6-20% damage reduction on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Health change (HP)** | 20 | 28 | 36 | 44 | 52 | 60 | 68 | 75 |
| **Damage absorbed** | 6% | 8% | 10% | 12% | 14% | 16% | 18% | 20% |

### 2. Frenzy

On kill (3-6s): +12-28% speed, 50-100% inf ammo, +5-15 HP.

**Trigger:** On Kill · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Infinite ammo · chance (%)** | 50 | 58 | 66 | 74 | 82 | 88 | 94 | 100 |
| **Infinite ammo · duration (s)** | 3.0 | 3.4 | 3.8 | 4.2 | 4.7 | 5.1 | 5.6 | 6.0 |
| **Move speed change** | +12% | +14% | +16% | +19% | +21% | +23% | +26% | +28% |
| **Speed · duration (s)** | 3.0 | 3.4 | 3.8 | 4.2 | 4.7 | 5.1 | 5.6 | 6.0 |
| **Health change (HP)** | 5 | 7 | 8 | 9 | 11 | 12 | 14 | 15 |

- Max HP cap: **200 HP**

### 3. Nerves of Steel

45-100% (1/rd): survive fatal hit w/ 15-45 HP + 0.8-2s god.

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cheat death · chance (%)** | 45 | 53 | 61 | 69 | 77 | 85 | 92 | 100 |
| **Cheat death · survive hp** | 15 | 19 | 23 | 28 | 32 | 36 | 40 | 45 |
| **Cheat death · invuln duration (s)** | 0.8 | 1.0 | 1.15 | 1.3 | 1.5 | 1.65 | 1.8 | 2.0 |

- Max **1x** per round

### 4. Ignore Pain (Ultimate)

1.2-2.8s Ignore Pain: shrug hits, red rage, +15-30% rof.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** explosion

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 28.0 | 26.0 | 24.5 | 23.0 | 21.0 | 19.5 | 18.0 | 16.0 |
| **Evasion · duration (s)** | 1.2 | 1.4 | 1.6 | 1.8 | 2.0 | 2.2 | 2.5 | 2.8 |
| **Archon · duration (s)** | 1.2 | 1.4 | 1.6 | 1.8 | 2.0 | 2.2 | 2.5 | 2.8 |
| **Archon · attack speed** | 1.15 | 1.17 | 1.19 | 1.21 | 1.23 | 1.25 | 1.28 | 1.3 |
| **Archon · speed multiplier** | 1.1 | 1.11 | 1.13 | 1.14 | 1.15 | 1.17 | 1.18 | 1.2 |

- Infinite magazine ammo while in Archon Form

---

← [Warden](Warden) · [All Races](Races) · [Field Medic](Field-Medic) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/barbarian.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview barbarian` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
