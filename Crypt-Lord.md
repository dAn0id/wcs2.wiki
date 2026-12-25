[← Back to All Races](Races)

# Crypt Lord

> Once the mighty kings of the subterranean spider kingdom of Azjol-Nerub

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 30 |
| **Max Level** | 32 |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `crypt_lord` (`configs/races/crypt_lord.json`) |

## Skills

### 1. Impale

5-15% chance on hit to launch & shake the enemy.

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 5 | 7 | 9 | 11 | 12 | 13 | 14 | 15 |

### 2. Spiked carapace

Absorb 5-20% incoming damage & reflect 3-7 damage.

**Trigger:** On Spawn (Passive) · **Max Level:** 8 · **Damage type** reflection

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Damage absorbed** | 5% | 8% | 10% | 12% | 14% | 16% | 18% | 20% |

### 3. Shadow strike

5-15% chance on hit for +12-17 extra damage.

**Trigger:** On Hit (Attacker) · **Max Level:** 8 · **Damage type** shadow

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance (%)** | 5 | 7 | 9 | 11 | 12 | 13 | 14 | 15 |

### 4. Locust swarm *(Ultimate)*

35 dmg to random enemy; +35 HP & +5-40 armor (cap 225).

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8 · **Damage type** life_drain

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown (s)** | 25 | 22 | 20 | 19 | 18 | 17 | 16 | 15 |
| **Random enemy drain · armor** | 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 |

---

← [Blood Mage](Blood-Mage) · [All Races](Races) · [Warden](Warden) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/crypt_lord.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview crypt_lord` to preview this bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
