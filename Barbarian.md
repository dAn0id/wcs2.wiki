[← Back to All Races](Races)

# Barbarian

> Towering frontline juggernaut (1.2x scale, fall immunity) — Tough as Nails, Frenzy, Nerves of Steel & Ignore Pain

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 40 |
| **Max Level** | 32 (uncapped) |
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
| **Bonus HP** | +20 HP | +28 HP | +36 HP | +44 HP | +52 HP | +60 HP | +68 HP | +75 HP |
| **Damage Reduction** | 6% | 8% | 10% | 12% | 14% | 16% | 18% | 20% |

### 2. Frenzy

On kill (3-6s): +12-28% speed, 50-100% inf ammo, +5-15 HP.

**Trigger:** On Kill · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance** | 50 | 58 | 66 | 74 | 82 | 88 | 94 | 100 |
| **Duration** | 3 | 3.4 | 3.8 | 4.2 | 4.7 | 5.1 | 5.6 | 6 |
| **Move Speed** | +12% | +14% | +16% | +19% | +21% | +23% | +26% | +28% |
| **Speed Duration** | 3s | 3.4s | 3.8s | 4.2s | 4.7s | 5.1s | 5.6s | 6s |
| **Bonus HP** | +5 HP | +7 HP | +8 HP | +9 HP | +11 HP | +12 HP | +14 HP | +15 HP |

- Max HP cap: **200 HP**

### 3. Nerves of Steel

45-100% (1/rd): survive fatal hit w/ 15-45 HP + 0.8-2s god.

**Trigger:** When Hit (Victim) · **Max Level:** 8

- Max **1x** per round

### 4. Ignore Pain (Ultimate)

1.2-2.8s Ignore Pain: shrug hits, red rage, +15-30% rof.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 28s | 26s | 24.5s | 23s | 21s | 19.5s | 18s | 16s |
| **Duration** | 1.2s | 1.4s | 1.6s | 1.8s | 2s | 2.2s | 2.5s | 2.8s |
| **Move Speed** | +10% | +11% | +13% | +14% | +15% | +17% | +18% | +20% |
| **Attack Speed** | +15% | +17% | +19% | +21% | +23% | +25% | +28% | +30% |

- Infinite magazine ammo while in Archon Form

---

← [Warden](Warden) · [All Races](Races) · [Field Medic](Field-Medic) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/barbarian.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview barbarian` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
