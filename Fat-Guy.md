[← Back to All Races](Races)

# Fat Guy

> Fat Guy slow. Fat Guy cozy.

Fat Guy is a close-range tank. Use cover while Comfort Food restores your health, or spend $300 on Midnight Snack when you need to get back into the fight quickly.

## Overview

**[Workshop model](Player-Models#models-by-race)** · Fat Guy with red T and blue CT accents.

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Total Level 100 |
| **Max Level** | 40 |
| **Skills** | 5 |
| **Categories** | Standard races, All races |
| **Config Key** | `fat_guy` (`configs/races/fat_guy.json`) |

## Innate traits

You spawn with **+40 HP** (normally 140 HP) and take **no fall damage**. Your model is 15% larger, you move 15% slower and gravity is 25% stronger, reducing your jump height.

## Skills

### 1. Thick Skin

Spawn with a helmet and extra armor. Your total armor caps at **200**.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Bonus armor** | 25 | 35 | 45 | 55 | 65 | 75 | 85 | 100 |

### 2. Comfort Food

Regenerate health every **3 seconds** up to **140 HP**.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **HP per tick** | 2 | 3 | 4 | 5 | 5–6 | 6 | 7 | 8 |

### 3. Belly Bounce

When an enemy hits you, you have a chance to knock them back and deal damage to them.

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Chance** | 10% | 13% | 16% | 19% | 21% | 24% | 27% | 30% |
| **Reflected damage** | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 20 |

### 4. Midnight Snack (Ability)

Spend **$300** to heal instantly, up to your maximum health.

**Trigger:** Ability (`ability` bind) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 25s | 24s | 22s | 21s | 19s | 18s | 16s | 15s |
| **HP restored** | 20 | 25 | 30 | 35 | 40 | 45 | 50 | 60 |

### 5. Belly Stomp (Ultimate)

Activate while standing on the ground to jump. On landing, you knock back nearby enemies and shake their screens. Damage is highest at the center and drops to 25% at the edge. Enemies with ultimate immunity are unaffected.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cooldown** | 30s | 28s | 26s | 25s | 23s | 22s | 20s | 18s |
| **Peak damage** | 25 | 30 | 35 | 40 | 45 | 50 | 55 | 65 |
| **Radius (units)** | 250 | 280 | 310 | 340 | 360 | 390 | 420 | 450 |
| **Knockback force** | 250 | 290 | 335 | 380 | 420 | 465 | 510 | 550 |
| **Screen shake** | 0.4s | 0.47s | 0.54s | 0.61s | 0.69s | 0.76s | 0.83s | 0.9s |

---

← [Archon Sorcerer](Archon-Sorcerer) · [All Races](Races) · [Flame Predator](Flame-Predator) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/races/fat_guy.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview fat_guy` to preview the skill bar for 15 seconds. Values shown are the WCS2 3.6.2 defaults. Servers can customize them.
