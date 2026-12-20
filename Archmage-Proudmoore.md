# Archmage Proudmoore

A powerful archmage of the Proudmoore family

Required total level: 0 · Max race level: 24 · Skills: 4 · Categories: Standard races, All races · Author: Fast.Food & Manifest

## Skills

### Earthquake

2-10% chance on hit to shake the enemy's view.

- Trigger: On hit (attacker) · Max level: 6
- Chance per level (%): 2, 4, 6, 8, 9, 10

### Broom of velocity

Grants 10-35% faster movement & fly speed.

- Trigger: On spawn · Max level: 6
- Effects:
  - **speed** (target: self)
    - value per level: 1.1, 1.15, 1.2, 1.25, 1.3, 1.35
    - mode: set

### Weapon of the sorcerer

30-60% chance on spawn for Deagle + M4A1-S.

- Trigger: On spawn · Max level: 6
- Chance per level (%): 30, 40, 45, 50, 55, 60
- Effects:
  - **give weapon** (target: self), delay 0.25s
    - weapons: weapon_deagle, weapon_m4a1_silencer
    - strip primary: yes
    - strip secondary: yes

### Lift off

Toggle flight and gain +5-20 HP while flying.

- Trigger: Ultimate (key bind) · Max level: 6 · Required race level: 8
- Cooldown per level (s): 6, 5, 4, 3, 2, 1
- Effects:
  - **health** (target: self)
    - bonus hp per level: 5, 9, 12, 15, 18, 20
- Implemented by custom handler `archmage_lift_off`; exact values are defined in code, see the description above.

---

Values generated from the bundled race config (`archmage_proudmoore.json`), wcs2 v2.0.0. Server admins may override them in their own config.
