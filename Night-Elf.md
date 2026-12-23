[← Back to All Races](Races)

# Night Elf

> An elf descendant from Teldrassil

## Overview

| Property | Value |
| --- | --- |
| **Unlock Requirement** | Starter (Total Level 0) |
| **Max Level** | 32 (uncapped) |
| **Skills** | 4 |
| **Categories** | Standard races |
| **Config Key** | `night_elves` (`configs/races/night_elves.json`) |

## Skills

### 1. Evasion

5-20% chance to evade incoming attacks.

**Trigger:** On Spawn (Passive) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Evade Chance** | 5% | 7% | 9% | 12% | 15% | 17% | 19% | 20% |

### 2. Thorns aura

1-8% chance to reflect 5-8 to 12-15 dmg on hit.

**Trigger:** When Hit (Victim) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 1% | 2% | 3% | 4% | 5% | 6% | 7% | 8% |
| **Reflected Damage** | 5–8 | 6–9 | 7–10 | 9–12 | 9–13 | 11–13 | 11–14 | 12–15 |

### 3. Trueshot aura

5-15% chance to deal 5-8 to 18-21 extra dmg.

**Trigger:** On Hit (Attacker) · **Max Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proc Chance** | 5% | 7% | 9% | 11% | 12% | 13% | 14% | 15% |
| **Bonus Damage** | 5–8 | 7–11 | 11–14 | 12–15 | 13–16 | 15–18 | 17–20 | 18–21 |

### 4. Entangling roots *(Ultimate)*

Freeze enemies within 225-400u for 2-3 seconds.

**Trigger:** Ultimate (`ultimate` bind) · **Max Level:** 8 · **Required Race Level:** 8

| Stat | Lv 1 | Lv 2 | Lv 3 | Lv 4 | Lv 5 | Lv 6 | Lv 7 | Lv 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Freeze Radius** | 225u | 250u | 275u | 300u | 325u | 350u | 375u | 400u |
| **Freeze Duration** | 2s | 2.2s | 2.35s | 2.5s | 2.6s | 2.75s | 2.9s | 3s |

- Cooldown: **30s**

---

← [Human Alliance](Human-Alliance) · [All Races](Races) · [Orcish Horde](Orcish-Horde) →

[Default race file](https://github.com/dAn0id/wcs2/blob/v3.2.0/src/WCS2/configs/races/night_elves.json) · [Skill effects](Skill-Effects#effect-names-by-race)

Use `!skillpreview night_elves` to preview this bar for 15 seconds. Values shown are the WCS2 3.2.0 defaults. Servers can customize them.
