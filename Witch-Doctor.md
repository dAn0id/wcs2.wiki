# Witch Doctor

Diablo 3 inspired voodoo caster — toxic smoke clouds, chicken hex, spirit walk escape and a soul-harvesting ultimate

Required total level: 50 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Toxic Cloud

Smokes bloom into toxic clouds: 2-6 poison dmg/0.5s, 5-20% slow (130-200u). Smoke restocks every 14-7s.

- Trigger: On spawn · Max level: 8
- Effects:
  - **poison smoke** (target: self)
    - damage per level: 2, 2.5, 3, 3.5, 4, 4.5, 5, 6
    - radius per level: 130, 140, 150, 160, 170, 180, 190, 200
    - slow amount per level: 0.05, 0.07, 0.09, 0.11, 0.13, 0.15, 0.17, 0.2
    - affect self: no
    - can kill: yes
    - duration: 0
    - fade: yes
    - hit allies: no
    - ignore armor: no
    - interval: 0.5
    - max cloud duration: 18
  - **instant restock** (target: self)
    - interval per level: 14, 13, 12, 11, 10, 9, 8, 7
    - duration: 0
    - immediate: yes
    - max grants: 0
    - only if missing: yes
    - weapon: weapon_smokegrenade

### Hex

Aim at an enemy ('ability' bind): turn them into a knife-only chicken taking +10-30% damage for 1.2-2.6s.

- Trigger: Ability (key bind) · Max level: 8
- Cooldown per level (s): 24, 22, 21, 19, 18, 16, 15, 14
- Effects:
  - **hex chicken** (target: victim)
    - damage amp per level: 1.1, 1.13, 1.16, 1.19, 1.22, 1.25, 1.28, 1.3
    - duration per level: 1.2, 1.4, 1.6, 1.8, 2, 2.2, 2.4, 2.6
    - range per level: 800, 850, 900, 950, 1000, 1050, 1100, 1100
    - knife only: yes
    - require los: yes

### Spirit Walk

12-26% when hit: phase into the spirit realm for 1.2-2.4s with +20-45% speed and near-invisibility.

- Trigger: When hit (victim) · Max level: 8
- Chance per level (%): 12, 14, 16, 18, 20, 22, 24, 26
- Cooldown per level (s): 20, 19, 18, 17, 16, 15, 13, 12
- Effects:
  - **spirit walk** (target: self)
    - duration per level: 1.2, 1.4, 1.6, 1.7, 1.9, 2, 2.2, 2.4
    - speed multiplier per level: 1.2, 1.24, 1.27, 1.31, 1.34, 1.38, 1.41, 1.45
    - alpha: 40
    - break on attack: yes

### Soul Harvest (Ultimate)

Drain up to 3-5 nearby enemies (325-500u) for 8-20 dmg each; gain temp HP and +3-7% damage per soul for 5s.

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 30, 29, 27, 26, 24, 23, 21, 20
- Effects:
  - **soul harvest** (target: self)
    - damage per level: 8, 10, 11, 13, 15, 16, 18, 20
    - damage bonus per stack per level: 0.03, 0.04, 0.04, 0.05, 0.05, 0.06, 0.06, 0.07
    - hp per stack per level: 8, 9, 11, 12, 14, 15, 17, 18
    - max stacks per level: 3, 3, 4, 4, 4, 5, 5, 5
    - radius per level: 325, 350, 375, 400, 425, 450, 475, 500
    - duration: 5
    - ignore armor: no
    - speed bonus per stack: 0.03

---

Values generated from the bundled race config (`witch_doctor.json`), wcs2 v2.0.0. Server admins may override them in their own config.
