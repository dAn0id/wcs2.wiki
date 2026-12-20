# Cryomancer

Master of frost — immune to freeze effects, chilling bullets, frost armor, permafrost slow aura, and Frost Nova

Required total level: 60 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Chilling Bullets

18-46% on hit: slow enemy to 0.78-0.50x (1.5-2.9s).

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 18, 22, 26, 30, 34, 38, 42, 46
- Effects:
  - **speed** (target: victim)
    - value per level: 0.78, 0.74, 0.7, 0.66, 0.62, 0.58, 0.54, 0.5
    - duration per level: 1.5, 1.7, 1.9, 2.1, 2.3, 2.5, 2.7, 2.9
    - mode: multiply
  - **fade** (target: victim)
    - duration: 0.5
    - hold ratio: 0.3

### Frost Armor

Absorb 10-50% damage, reflect 1-5 to 20-30 cold dmg.

- Trigger: On spawn · Max level: 8
- Effects:
  - **damage absorb** (target: self)
    - absorb per level: 0.1, 0.16, 0.22, 0.28, 0.34, 0.4, 0.45, 0.5
    - mirror min per level: 1, 2, 2, 3, 3, 4, 4, 5
    - mirror max per level: 20, 21, 23, 24, 26, 27, 29, 30

### Permafrost Aura

Aura (180-360u) slows nearby enemies to 0.85-0.60x.

- Trigger: On spawn · Max level: 8
- Effects:
  - **aura** (target: enemy)
    - radius per level: 180, 205, 230, 255, 280, 305, 330, 360
    - value per level: 0.85, 0.82, 0.78, 0.75, 0.71, 0.68, 0.64, 0.6
    - effect: slow
    - interval: 1
    - duration: 0
    - chance: 100

### Frost Nova (Ultimate)

AoE (220-350u): 1.0-2.0s freeze + 20-45 dmg (18-10s CD).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 18, 16.9, 15.7, 14.6, 13.4, 12.3, 11.1, 10
- Effects:
  - **aoe freeze** (target: self)
    - radius per level: 220, 239, 257, 276, 294, 313, 331, 350
    - duration per level: 1, 1.14, 1.29, 1.43, 1.57, 1.71, 1.86, 2
    - damage per level: 20, 24, 27, 31, 34, 38, 41, 45

---

Values generated from the bundled race config (`cryomancer.json`), wcs2 v2.0.0. Server admins may override them in their own config.
