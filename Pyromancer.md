# Pyromancer

Master of fire — immune to burn damage (including own fire), explosive throwables, burning bullets, and targeted fire blasts

Required total level: 60 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Explosive Throwables

Molotovs/Incendiaries blast for 35-70 AoE (140-280u).

- Trigger: On spawn · Max level: 8
- Effects:
  - **explosive molotov** (target: self)
    - damage per level: 35, 40, 45, 50, 55, 60, 65, 70
    - radius per level: 140, 160, 180, 200, 220, 240, 260, 280
    - min damage: 5
    - speed: 1800
    - duration: 0
    - include incendiary: yes

### Restock Throwables

Auto-restocks your Molotov every 10-3s.

- Trigger: On spawn · Max level: 8
- Effects:
  - **instant restock** (target: self)
    - interval per level: 10, 9, 8, 7, 6, 5, 4, 3
    - weapon: weapon_molotov
    - only if missing: yes
    - immediate: yes
    - duration: 0
    - max grants: 0

### Ignite Enemies

18-46% on hit: burn enemy 2-5.5s (2-9 dmg/tick).

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 18, 22, 26, 30, 34, 38, 42, 46
- Effects:
  - **burn dot** (target: victim)
    - duration per level: 2, 2.5, 3, 3.5, 4, 4.5, 5, 5.5
    - damage per tick per level: 2, 3, 4, 5, 6, 7, 8, 9
    - interval: 0.75

### Solar Detonation (Ultimate)

Blast enemy under crosshair: 35-70 AoE dmg (160-300u).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 20, 18, 16, 14, 12, 10, 8, 6
- Effects:
  - **aim explosion** (target: self)
    - damage per level: 35, 40, 45, 50, 55, 60, 65, 70
    - radius per level: 160, 180, 200, 220, 240, 260, 280, 300
    - max distance: 1500
    - min damage: 10
    - aim cone degrees: 8
    - require los: yes

---

Values generated from the bundled race config (`pyromancer.json`), wcs2 v2.0.0. Server admins may override them in their own config.
