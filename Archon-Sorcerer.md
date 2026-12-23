[← Back to All Races](Races)

# Archon Sorcerer

> Glass-cannon mage (50 base HP) — fall immunity, arcane bolts, energy armor, splash bursts & Archon Form

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 80 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **50 Base HP**, **Fall Damage Immunity** |
| **Config Key** | `archon_sorcerer` (`configs/races/archon_sorcerer.json`) |

## Skills

### 1. Arcane Bolts

15-36% on hit: +6-20 arcane bonus damage.

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 15% | 18% | 21% | 24% | 27% | 30% | 33% | 36% |
| **Bonus Damage** | +6 | +8 | +10 | +12 | +14 | +16 | +18 | +20 |

### 2. Energy Armor

Absorb 8-22% dmg, reflect 2-8 dmg & +10-45 bonus HP.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Damage Reduction** | 8% | 10% | 12% | 14% | 16% | 18% | 20% | 22% |
| **Mirror Reflect** | 2–4 | 2–5 | 3–5 | 3–6 | 4–6 | 4–7 | 5–7 | 5–8 |
| **Bonus HP** | +10 HP | +15 HP | +20 HP | +25 HP | +30 HP | +35 HP | +40 HP | +45 HP |

### 3. Arcane Splash

16-44% on hit: 25-50% AoE splash damage (180u).

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 16% | 20% | 24% | 28% | 32% | 36% | 40% | 44% |
| **Splash Damage** | 25% | 29% | 32% | 36% | 39% | 43% | 46% | 50% |

- Splash radius: **180u**
- Splash damage clamp: **4–35 dmg**

### 4. Archon Form (Ultimate)

4-7.5s Archon: +20-45% dmg, +15-30% spd, +10-50 temp HP.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 28s | 26s | 24.5s | 23s | 21s | 19.5s | 18s | 16s |
| **Duration** | 4s | 4.5s | 5s | 5.5s | 6s | 6.5s | 7s | 7.5s |
| **Damage Bonus** | +20% | +24% | +28% | +31% | +35% | +38% | +42% | +45% |
| **Move Speed** | +15% | +17% | +19% | +21% | +23% | +25% | +28% | +30% |
| **Attack Speed** | +15% | +16% | +18% | +19% | +21% | +22% | +24% | +25% |
| **Damage Reduction** | 20% | 22% | 24% | 26% | 28% | 30% | 33% | 35% |
| **Temp Bonus HP** | +10 HP | +15 HP | +20 HP | +26 HP | +32 HP | +38 HP | +44 HP | +50 HP |
| **Activation Blast** | 15 dmg | 19 dmg | 23 dmg | 27 dmg | 30 dmg | 33 dmg | 37 dmg | 40 dmg |

- Infinite magazine ammo while in Archon Form
- Activation blast radius: **220u**

---

← [Trickster](Trickster) · [All Races](Races) · [Flame Predator](Flame-Predator) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/archon_sorcerer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview archon_sorcerer` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
