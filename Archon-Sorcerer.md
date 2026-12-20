# Archon Sorcerer

Glass-cannon mage (50 base HP) — fall immunity, arcane bolts, energy armor, splash bursts & Archon Form

Required total level: 80 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Arcane Bolts

15-36% on hit: +6-20 arcane bonus damage.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 15, 18, 21, 24, 27, 30, 33, 36
- Effects:
  - **bonus damage** (target: victim)
    - damage per level: 6, 8, 10, 12, 14, 16, 18, 20
    - ignore armor: no

### Energy Armor

Absorb 8-22% dmg, reflect 2-8 dmg & +10-45 bonus HP.

- Trigger: On spawn · Max level: 8
- Effects:
  - **damage absorb** (target: self)
    - absorb per level: 0.08, 0.1, 0.12, 0.14, 0.16, 0.18, 0.2, 0.22
    - mirror min per level: 2, 2, 3, 3, 4, 4, 5, 5
    - mirror max per level: 4, 5, 5, 6, 6, 7, 7, 8
  - **health** (target: self)
    - amount per level: 10, 15, 20, 25, 30, 35, 40, 45
    - mode: add
    - update max health: yes

### Arcane Splash

16-44% on hit: 25-50% AoE splash damage (180u).

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 16, 20, 24, 28, 32, 36, 40, 44
- Effects:
  - **splash damage** (target: victim)
    - percent per level: 25, 29, 32, 36, 39, 43, 46, 50
    - radius: 180
    - min damage: 4
    - max damage: 35
    - falloff: yes

### Archon Form (Ultimate)

4-7.5s Archon: +20-45% dmg, +15-30% spd, +10-50 temp HP.

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 28, 26, 24.5, 23, 21, 19.5, 18, 16
- Effects:
  - **archon** (target: self)
    - duration per level: 4, 4.5, 5, 5.5, 6, 6.5, 7, 7.5
    - damage multiplier per level: 1.2, 1.24, 1.28, 1.31, 1.35, 1.38, 1.42, 1.45
    - speed multiplier per level: 1.15, 1.17, 1.19, 1.21, 1.23, 1.25, 1.28, 1.3
    - damage absorb per level: 0.2, 0.22, 0.24, 0.26, 0.28, 0.3, 0.33, 0.35
    - attack speed per level: 1.15, 1.16, 1.18, 1.19, 1.21, 1.22, 1.24, 1.25
    - bonus hp per level: 10, 15, 20, 26, 32, 38, 44, 50
    - blast damage per level: 15, 19, 23, 27, 30, 33, 37, 40
    - temporary bonus hp: yes
    - infinite ammo chance: 100
    - blast radius: 220

---

Values generated from the bundled race config (`archon_sorcerer.json`), wcs2 v2.0.0. Server admins may override them in their own config.
