# Night Elf

An elf descendant from Teldrassil

Required total level: 0 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Evasion

5-20% chance to evade incoming attacks.

- Trigger: On spawn · Max level: 8
- Effects:
  - **evasion** (target: self)
    - chance per level: 5, 7, 9, 12, 15, 17, 19, 20
    - duration: 0

### Thorns aura

1-8% chance to reflect 5-8 to 12-15 dmg on hit.

- Trigger: When hit (victim) · Max level: 8
- Chance per level (%): 1, 2, 3, 4, 5, 6, 7, 8
- Effects:
  - **reflect damage** (target: attacker)
    - min damage per level: 5, 6, 7, 9, 9, 11, 11, 12
    - max damage per level: 8, 9, 10, 12, 13, 13, 14, 15

### Trueshot aura

5-15% chance to deal 5-8 to 18-21 extra dmg.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 5, 7, 9, 11, 12, 13, 14, 15
- Effects:
  - **bonus damage** (target: victim)
    - min damage per level: 5, 7, 11, 12, 13, 15, 17, 18
    - max damage per level: 8, 11, 14, 15, 16, 18, 20, 21

### Entangling roots

Freeze enemies within 225-400u for 2-3 seconds.

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 30
- Effects:
  - **aoe freeze** (target: nearby_enemies)
    - radius per level: 225, 250, 275, 300, 325, 350, 375, 400
    - duration per level: 2, 2.2, 2.35, 2.5, 2.6, 2.75, 2.9, 3
    - max targets: 20

---

Values generated from the bundled race config (`night_elves.json`), wcs2 v2.0.0. Server admins may override them in their own config.
