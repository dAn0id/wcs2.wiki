# Shadow Hunter

Will not rest until his prey has fallen

Required total level: 0 · Max race level: 20 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Healing Wave

Heal yourself & allies within 250u (up to 175 HP).

- Trigger: On spawn · Max level: 5
- Effects:
  - **regen** (target: self)
    - min heal per level: 2, 3, 4, 5, 6
    - max heal: 10
    - min interval: 5
    - max interval: 8
    - max cap: 175
    - radius: 250

### Hex

10% on hit: slow enemy to 85-65% for 1-3s.

- Trigger: On hit (attacker) · Max level: 5
- Chance per level (%): 10
- Effects:
  - **speed** (target: victim)
    - value per level: 0.85, 0.8, 0.75, 0.7, 0.65
    - duration per level: 1, 1.5, 2, 2.5, 3
    - mode: set

### Serpent ward

Place up to 3 wards: 10-20 DPS + slow ('ability' bind).

- Trigger: Ability (key bind) · Max level: 5
- Cooldown per level (s): 6, 5, 4, 3, 2
- Implemented by custom handler `shadow_hunter_ward`; exact values are defined in code, see the description above.

### Big bad voodoo

75% chance to dodge all attacks for 1-3s.

- Trigger: Ultimate (key bind) · Max level: 5 · Required race level: 8
- Cooldown per level (s): 30, 28, 27, 26, 25
- Effects:
  - **evasion** (target: self)
    - duration per level: 1, 1.5, 2, 2.5, 3
    - chance: 75

---

Values generated from the bundled race config (`shadow_hunter.json`), wcs2 v2.0.0. Server admins may override them in their own config.
