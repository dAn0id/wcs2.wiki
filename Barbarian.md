# Barbarian

Towering frontline juggernaut (1.2x scale, fall immunity) — Tough as Nails, Frenzy, Nerves of Steel & Ignore Pain

Required total level: 40 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Tough as Nails

+20-75 bonus HP & 6-20% damage reduction on spawn.

- Trigger: On spawn · Max level: 8
- Effects:
  - **health** (target: self)
    - amount per level: 20, 28, 36, 44, 52, 60, 68, 75
    - mode: add
    - update max health: yes
  - **damage absorb** (target: self)
    - absorb per level: 0.06, 0.08, 0.1, 0.12, 0.14, 0.16, 0.18, 0.2
    - mirror min: 0
    - mirror max: 0

### Frenzy

On kill (3-6s): +12-28% speed, 50-100% inf ammo, +5-15 HP.

- Trigger: On kill · Max level: 8
- Effects:
  - **infinite ammo** (target: self)
    - chance per level: 50, 58, 66, 74, 82, 88, 94, 100
    - duration per level: 3, 3.4, 3.8, 4.2, 4.7, 5.1, 5.6, 6
  - **speed** (target: self)
    - value per level: 1.12, 1.14, 1.16, 1.19, 1.21, 1.23, 1.26, 1.28
    - duration per level: 3, 3.4, 3.8, 4.2, 4.7, 5.1, 5.6, 6
    - mode: multiply
  - **health** (target: self)
    - amount per level: 5, 7, 8, 9, 11, 12, 14, 15
    - mode: add
    - max cap: 200
    - update max health: no

### Nerves of Steel

45-100% (1/rd): survive fatal hit w/ 15-45 HP + 0.8-2s god.

- Trigger: When hit (victim) · Max level: 8
- Effects:
  - **cheat death** (target: self)
    - chance per level: 45, 53, 61, 69, 77, 85, 92, 100
    - survive hp per level: 15, 19, 23, 28, 32, 36, 40, 45
    - invuln duration per level: 0.8, 1, 1.15, 1.3, 1.5, 1.65, 1.8, 2
    - max per round: 1

### Ignore Pain (Ultimate)

1.2-2.8s Ignore Pain: shrug hits, red rage, +15-30% rof.

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 28, 26, 24.5, 23, 21, 19.5, 18, 16
- Effects:
  - **evasion** (target: self)
    - duration per level: 1.2, 1.4, 1.6, 1.8, 2, 2.2, 2.5, 2.8
    - chance: 100
  - **archon** (target: self)
    - duration per level: 1.2, 1.4, 1.6, 1.8, 2, 2.2, 2.5, 2.8
    - attack speed per level: 1.15, 1.17, 1.19, 1.21, 1.23, 1.25, 1.28, 1.3
    - speed multiplier per level: 1.1, 1.11, 1.13, 1.14, 1.15, 1.17, 1.18, 1.2
    - damage multiplier: 1
    - damage absorb: 0.85
    - infinite ammo chance: 100
    - bonus hp: 0
    - blast damage: 0

---

Values generated from the bundled race config (`barbarian.json`), wcs2 v2.0.0. Server admins may override them in their own config.
