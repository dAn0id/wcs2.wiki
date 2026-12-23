[← Back to All Races](Races)

# Witch Doctor

> Diablo 3 inspired voodoo caster — toxic smoke clouds, chicken hex, spirit walk escape and a soul-harvesting ultimate

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 50 |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `witch_doctor` (`configs/races/witch_doctor.json`) |

## Skills

### 1. Toxic Cloud

Smokes bloom into toxic clouds: 2-6 poison dmg/0.5s, 5-20% slow (130-200u). Smoke restocks every 14-7s.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Poison Dmg / Tick** | 2 | 2.5 | 3 | 3.5 | 4 | 4.5 | 5 | 6 |
| **Cloud Radius** | 130u | 140u | 150u | 160u | 170u | 180u | 190u | 200u |
| **Cloud Slow** | 5% | 7% | 9% | 11% | 13% | 15% | 17% | 20% |
| **Smoke Grenade Restock** | Every 14s | Every 13s | Every 12s | Every 11s | Every 10s | Every 9s | Every 8s | Every 7s |

- Ticks every **0.5s** (cloud lasts up to **18s**)

### 2. Hex *(Ability)*

Aim at an enemy ('ability' bind): turn them into a knife-only chicken taking +10-30% damage for 1.2-2.6s.

**Trigger:** Ability (`ability` bind) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 24s | 22s | 21s | 19s | 18s | 16s | 15s | 14s |
| **Hex Duration** | 1.2s | 1.4s | 1.6s | 1.8s | 2s | 2.2s | 2.4s | 2.6s |
| **Extra Damage Taken** | +10% | +13% | +16% | +19% | +22% | +25% | +28% | +30% |
| **Cast Range** | 800u | 850u | 900u | 950u | 1000u | 1050u | 1100u | 1100u |

- Target is locked to knife only while hexed
- Requires line of sight

### 3. Spirit Walk

12-26% when hit: phase into the spirit realm for 1.2-2.4s with +20-45% speed and near-invisibility.

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 12% | 14% | 16% | 18% | 20% | 22% | 24% | 26% |
| **Cooldown** | 20s | 19s | 18s | 17s | 16s | 15s | 13s | 12s |
| **Phase Duration** | 1.2s | 1.4s | 1.6s | 1.7s | 1.9s | 2s | 2.2s | 2.4s |
| **Move Speed** | +20% | +24% | +27% | +31% | +34% | +38% | +41% | +45% |

- Ends early if you attack

### 4. Soul Harvest (Ultimate)

Drain up to 3-5 nearby enemies (325-500u) for 8-20 dmg each; gain temp HP and +3-7% damage per soul for 5s.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 30s | 29s | 27s | 26s | 24s | 23s | 21s | 20s |
| **Drain Damage** | 8 | 10 | 11 | 13 | 15 | 16 | 18 | 20 |
| **Max Souls** | 3 | 3 | 4 | 4 | 4 | 5 | 5 | 5 |
| **Temp HP / Soul** | +8 HP | +9 HP | +11 HP | +12 HP | +14 HP | +15 HP | +17 HP | +18 HP |
| **Damage / Soul** | +3% | +4% | +4% | +5% | +5% | +6% | +6% | +7% |
| **Harvest Radius** | 325u | 350u | 375u | 400u | 425u | 450u | 475u | 500u |

- Buff duration: **5s**
- Bonus speed per soul: **+3%**

---

← [Succubus Hunter](Succubus-Hunter) · [All Races](Races) · [Cryomancer](Cryomancer) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/witch_doctor.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview witch_doctor` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
