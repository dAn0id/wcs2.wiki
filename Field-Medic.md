[← Back to All Races](Races)

# Field Medic

> Resilient combat support — bonus health and armor, timed self-dressing heal, reactive sprint under fire, and a Mass Resurrection ultimate.

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 50 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `field_medic` (`configs/races/field_medic.json`) |

## Skills

### 1. Triage

Grants +5-25 bonus HP (cap 125) and +0-35 bonus armor (cap 135, no helmet) on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Bonus HP** | +5 HP | +8 HP | +11 HP | +14 HP | +17 HP | +20 HP | +23 HP | +25 HP |
| **Bonus Armor** | 0 | +5 | +10 | +15 | +20 | +25 | +30 | +35 |

- Max HP cap: **125 HP**

### 2. Field Dressing (Ability)

Self-heal 2-6 HP/s for 4-8s (8-48 total HP, 30-16s CD).

**Trigger:** Ability (`ability` bind) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 30s | 28s | 26s | 24s | 22s | 20s | 18s | 16s |
| **Heal / Tick** | +2 HP | +2 HP | +3 HP | +3 HP | +4 HP | +4 HP | +5 HP | +6 HP |
| **Duration** | 4s | 4s | 5s | 5s | 6s | 6s | 7s | 8s |

- Ticks every **1s**

### 3. Combat Medic

10-24% chance when hit to sprint at +15-35% speed for 2.0-3.5s (20-12s CD).

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 10% | 12% | 14% | 16% | 18% | 20% | 22% | 24% |
| **Cooldown** | 20s | 18.9s | 17.7s | 16.6s | 15.4s | 14.3s | 13.1s | 12s |
| **Move Speed** | +115% | +118% | +121% | +124% | +127% | +130% | +133% | +135% |
| **Speed Duration** | 2s | 2.2s | 2.4s | 2.6s | 2.8s | 3s | 3.2s | 3.5s |

### 4. Mass Resurrection (Ultimate)

Revives 1-3 dead teammates at spawn with 40-75 HP (90-55s CD; disabled in FFA).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 90s | 85s | 80s | 75s | 70s | 65s | 60s | 55s |

---

← [Barbarian](Barbarian) · [All Races](Races) · [Succubus Hunter](Succubus-Hunter) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/field_medic.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview field_medic` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
