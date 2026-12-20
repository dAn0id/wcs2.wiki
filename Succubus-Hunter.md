# Succubus Hunter

A hunter striving to catch succubi demons

Required total level: 50 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Head hunter

2-10% on hit: +9-15 bonus dmg & collect skull (max 5).

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 2, 4, 5, 6, 7, 8, 9, 10
- Implemented by custom handler `succubus_skulls`; exact values are defined in code, see the description above.

### Incantation

15-100% on spawn: +10-50 HP & $150-$750 per skull.

- Trigger: On spawn · Max level: 8
- Chance per level (%): 15, 30, 45, 60, 70, 80, 90, 100
- Implemented by custom handler `succubus_skulls`; exact values are defined in code, see the description above.

### Tackle

Increases your jumping length.

- Trigger: On spawn · Max level: 8
- Effects:
  - **longjump** (target: self)
    - multiplier per level: 0.5, 0.9, 1.3, 1.7, 2.1, 2.4, 2.7, 3
    - mode: add

### Transformation

Spend 1 skull: +25% speed, +25 HP & 50% gravity.

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 30, 28, 25, 22, 19, 16, 13, 10
- Implemented by custom handler `succubus_skulls`; exact values are defined in code, see the description above.

---

Values generated from the bundled race config (`succubus_hunter.json`), wcs2 v2.0.0. Server admins may override them in their own config.
