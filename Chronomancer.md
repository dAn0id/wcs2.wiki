# Chronomancer

Time-bending caster — accelerates movement and fire rate, slows enemies on hit, locks foes in a stasis field, and rewinds through time.

Required total level: 65 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Temporal Haste

Accelerates your movement speed (+4-18%) and weapon fire rate (+4-18%) on spawn.

- Trigger: On spawn · Max level: 8
- Effects:
  - **speed** (target: self)
    - value per level: 1.04, 1.06, 1.08, 1.1, 1.12, 1.14, 1.16, 1.18
    - mode: set
  - **attack speed** (target: self)
    - multiplier per level: 1.04, 1.06, 1.08, 1.1, 1.12, 1.14, 1.16, 1.18
    - duration: 0

### Chrono Bullets

14-35% chance on hit to slow your target to 85-65% speed for 0.9-2.0s.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 14, 17, 20, 23, 26, 29, 32, 35
- Effects:
  - **speed** (target: victim)
    - value per level: 0.85, 0.82, 0.79, 0.76, 0.73, 0.7, 0.67, 0.65
    - duration per level: 0.9, 1.05, 1.2, 1.35, 1.5, 1.65, 1.8, 2
    - mode: set

### Time Distortion (Ability)

AoE stasis field (200-340u): 0.8-1.5s freeze + 10-25 dmg (22-12s CD).

- Trigger: Ability (key bind) · Max level: 8 · Required race level: 4
- Cooldown per level (s): 22, 20.6, 19.1, 17.7, 16.3, 14.9, 13.4, 12
- Effects:
  - **aoe freeze** (target: self)
    - radius per level: 200, 220, 240, 260, 280, 300, 320, 340
    - duration per level: 0.8, 0.9, 1, 1.1, 1.2, 1.3, 1.4, 1.5
    - damage per level: 10, 12, 14, 16, 18, 20, 22, 25

### Temporal Rewind (Ultimate)

Rewind position and higher HP back 2.0-5.5s in time (26-14s CD).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 26, 24.3, 22.6, 20.9, 19.1, 17.4, 15.7, 14
- Effects:
  - **rewind** (target: self)
    - seconds per level: 2, 2.5, 3, 3.5, 4, 4.5, 5, 5.5
    - restore health: yes
    - only higher health: yes

---

Values generated from the bundled race config (`chronomancer.json`), wcs2 v2.0.0. Server admins may override them in their own config.
