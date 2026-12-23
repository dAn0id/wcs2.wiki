[← Back to All Races](Races)

# Succubus Hunter

> A hunter striving to catch succubi demons

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 50 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `succubus_hunter` (`configs/races/succubus_hunter.json`) |

## Skills

### 1. Head hunter

2-10% on hit: +9-15 bonus dmg & collect skull (max 5).

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 2% | 4% | 5% | 6% | 7% | 8% | 9% | 10% |

- Custom handler: consumes collected enemy skulls for temporary health and damage bonuses.

### 2. Incantation

15-100% on spawn: +10-50 HP & $150-$750 per skull.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 15% | 30% | 45% | 60% | 70% | 80% | 90% | 100% |

- Custom handler: consumes collected enemy skulls for temporary health and damage bonuses.

### 3. Tackle

Increases your jumping length.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Multiplier** | 0.5 | 0.9 | 1.3 | 1.7 | 2.1 | 2.4 | 2.7 | 3 |

### 4. Transformation *(Ultimate)*

Spend 1 skull: +25% speed, +25 HP & 50% gravity.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 30s | 28s | 25s | 22s | 19s | 16s | 13s | 10s |

- Custom handler: consumes collected enemy skulls for temporary health and damage bonuses.

---

← [Field Medic](Field-Medic) · [All Races](Races) · [Witch Doctor](Witch-Doctor) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/succubus_hunter.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview succubus_hunter` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
