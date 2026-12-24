[← Back to All Races](Races)

# Warden

> The main Warden and prison keeper of The Vault of the Wardens

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 30 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `warden` (`configs/races/warden.json`) |

## Skills

### 1. Fan of knives

1-8% on hit: 8-19 AoE damage to enemies within 225u.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** physical

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |

- Radius: **225u**

### 2. Resistance

15-100% chance for enemy ultimate immunity.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 15 | 30 | 45 | 60 | 70 | 80 | 90 | 100 |

### 3. Shadow strike

5-15% on hit: poison target for 4 dmg/s over 4s.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** poison

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 5 | 7 | 9 | 11 | 12 | 13 | 14 | 15 |

### 4. Restoration *(Ultimate)*

Restore health below 175 HP (stronger at low HP).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 35 | 32 | 30 | 28 | 26 | 24 | 22 | 20 |

- Custom handler: grants a chance on death to respawn with your previous weapons intact.

---

← [Crypt Lord](Crypt-Lord) · [All Races](Races) · [Barbarian](Barbarian) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.5.0/src/WCS2/configs/races/warden.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview warden` to preview this bar for 15 seconds. Values shown are the WCS2 3.5.0 defaults. Servers can customize them.
