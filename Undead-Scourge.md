[← Back to All Races](Races)

# Undead Scourge

> An undead scourge from near Lordaeron area

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `undead_scourge` (`configs/races/undead_scourge.json`) |

## Skills

### 1. Vampiric aura

5-15% chance on hit to leech 12-20 HP (cap 260).

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 5% | 7% | 9% | 11% | 12% | 13% | 14% | 15% |

### 2. Unholy Aura

Run 10-45% faster on spawn.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Move Speed** | +110% | +115% | +120% | +125% | +130% | +135% | +140% | +145% |

### 3. Levitation

Reduce gravity to 92-35% for high jumps.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Gravity** | 92% | 84% | 76% | 68% | 60% | 52% | 44% | 35% |

### 4. Suicide bomber

20-65% on death: explode for 80-130 dmg (120-250u).

**Trigger:** On Death · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 20% | 30% | 40% | 45% | 50% | 55% | 60% | 65% |
| **AoE Damage** | 80 | 80 | 90 | 100 | 110 | 120 | 120 | 130 |
| **Radius** | 120u | 120u | 140u | 160u | 175u | 200u | 225u | 250u |

---

← [Shadow Hunter](Shadow-Hunter) · [All Races](Races) · [Blood Mage](Blood-Mage) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/undead_scourge.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview undead_scourge` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
