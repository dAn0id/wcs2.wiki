[← Back to All Races](Races)

# Archon Sorcerer

> Glass-cannon mage (50 base HP) — fall immunity, arcane bolts, energy armor, splash bursts & Archon Form

## Overview

**[Workshop model](Player-Models#models-by-race)** · Archon Sorcerer with red T and blue CT accents.

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 80 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Innate Passives** | **50 Base HP**, **Fall Damage Immunity** |
| **Config Key** | `archon_sorcerer` (`configs/races/archon_sorcerer.json`) |

## Skills

### 1. Arcane Bolts

15-36% on hit: +6-20 arcane bonus damage.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** physical

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 15 | 18 | 21 | 24 | 27 | 30 | 33 | 36 |
| **Bonus damage** | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |

### 2. Energy Armor

Absorb 8-22% dmg, reflect 2-8 dmg & +10-45 bonus HP.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Damage absorbed** | 8% | 10% | 12% | 14% | 16% | 18% | 20% | 22% |
| **Damage absorb · mirror min** | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 5 |
| **Damage absorb · mirror max** | 4 | 5 | 5 | 6 | 6 | 7 | 7 | 8 |
| **Health change (HP)** | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 |

### 3. Arcane Splash

16-44% on hit: 25-50% AoE splash damage (180u).

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** explosion

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 |
| **Splash damage (%)** | 25 | 29 | 32 | 36 | 39 | 43 | 46 | 50 |

- Splash radius: **180u**
- Splash damage clamp: **4–35 dmg**

### 4. Archon Form (Ultimate)

4-7.5s Archon: +20-45% dmg, +15-30% spd, +10-50 temp HP.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** explosion

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 28.0 | 26.0 | 24.5 | 23.0 | 21.0 | 19.5 | 18.0 | 16.0 |
| **Archon · duration (s)** | 4.0 | 4.5 | 5.0 | 5.5 | 6.0 | 6.5 | 7.0 | 7.5 |
| **Archon · damage multiplier** | 1.2 | 1.24 | 1.28 | 1.31 | 1.35 | 1.38 | 1.42 | 1.45 |
| **Archon · speed multiplier** | 1.15 | 1.17 | 1.19 | 1.21 | 1.23 | 1.25 | 1.28 | 1.3 |
| **Damage absorbed** | 20% | 22% | 24% | 26% | 28% | 30% | 33% | 35% |
| **Archon · attack speed** | 1.15 | 1.16 | 1.18 | 1.19 | 1.21 | 1.22 | 1.24 | 1.25 |
| **Archon · bonus hp** | 10 | 15 | 20 | 26 | 32 | 38 | 44 | 50 |
| **Archon · blast damage** | 15 | 19 | 23 | 27 | 30 | 33 | 37 | 40 |

- Infinite magazine ammo while in Archon Form
- Activation blast radius: **220u**

---

← [Trickster](Trickster) · [All Races](Races) · [Fat Guy](Fat-Guy) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/archon_sorcerer.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview archon_sorcerer` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
