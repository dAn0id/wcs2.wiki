# Cyclone Strike Monk

Agile martial artist (+20% speed, silent steps) — Exploding Palm, Dashing Strike, Blinding Flash & Cyclone Strike

Required total level: 70 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Exploding Palm

On kill: victim explodes for 25-65 AoE dmg (220u).

- Trigger: On kill · Max level: 8
- Effects:
  - **aoe damage** (target: victim)
    - damage per level: 25, 30, 36, 42, 48, 54, 60, 65
    - radius: 220
    - max targets: 10

### Dashing Strike

Double-jump air dash (650-950 force, 5-2s CD).

- Trigger: On spawn · Max level: 8
- Effects:
  - **air dash** (target: self)
    - force per level: 650, 700, 750, 800, 840, 880, 920, 950
    - cooldown per level: 5, 4.6, 4.2, 3.8, 3.4, 2.9, 2.5, 2
    - min z: 0.28

### Blinding Flash

14-42% when hit: blind attacker 0.9-2.0s (6-2.5s CD).

- Trigger: When hit (victim) · Max level: 8
- Chance per level (%): 14, 18, 22, 26, 30, 34, 38, 42
- Cooldown per level (s): 6, 5.5, 5, 4.5, 4, 3.5, 3, 2.5
- Effects:
  - **fade** (target: attacker)
    - duration per level: 0.9, 1.05, 1.2, 1.35, 1.5, 1.65, 1.8, 2
    - hold ratio: 0.6

### Cyclone Strike (Ultimate)

Pull enemies in 400u at crosshair (0.5-2s vortex).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 20, 18.5, 17, 15.5, 14, 12.5, 11, 10
- Effects:
  - **vortex** (target: self)
    - force per level: 450, 495, 540, 585, 625, 665, 710, 750
    - duration per level: 0.5, 0.75, 1, 1.25, 1.45, 1.65, 1.85, 2
    - damage per level: 2, 2, 3, 3, 4, 4, 5, 5
    - mode: crosshair
    - radius: 400
    - max distance: 1400
    - z lift: 175
    - interval: 0.25

---

Values generated from the bundled race config (`cyclone_strike_monk.json`), wcs2 v2.0.0. Server admins may override them in their own config.
