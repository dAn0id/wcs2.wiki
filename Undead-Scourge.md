# Undead Scourge

An undead scourge from near Lordaeron area

Required total level: 0 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Vampiric aura

5-15% chance on hit to leech 12-20 HP (cap 260).

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 5, 7, 9, 11, 12, 13, 14, 15
- Effects:
  - **vampiric** (target: self)
    - min heal: 12
    - max heal: 20
    - max cap: 260

### Unholy Aura

Run 10-45% faster on spawn.

- Trigger: On spawn · Max level: 8
- Effects:
  - **speed** (target: self)
    - value per level: 1.1, 1.15, 1.2, 1.25, 1.3, 1.35, 1.4, 1.45
    - mode: set

### Levitation

Reduce gravity to 92-35% for high jumps.

- Trigger: On spawn · Max level: 8
- Effects:
  - **gravity** (target: self), delay 0.2s
    - value per level: 0.92, 0.84, 0.76, 0.68, 0.6, 0.52, 0.44, 0.35
    - mode: set

### Suicide bomber

20-65% on death: explode for 80-130 dmg (120-250u).

- Trigger: On death · Max level: 8 · Required race level: 8
- Chance per level (%): 20, 30, 40, 45, 50, 55, 60, 65
- Effects:
  - **aoe damage** (target: nearby_enemies)
    - damage per level: 80, 80, 90, 100, 110, 120, 120, 130
    - radius per level: 120, 120, 140, 160, 175, 200, 225, 250
    - max targets: 20
    - refund if none: no

---

Values generated from the bundled race config (`undead_scourge.json`), wcs2 v2.0.0. Server admins may override them in their own config.
