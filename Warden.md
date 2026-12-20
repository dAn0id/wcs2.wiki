# Warden

The main Warden and prison keeper of The Vault of the Wardens

Required total level: 30 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Fan of knives

1-8% on hit: 8-19 AoE damage to enemies within 225u.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 1, 2, 3, 4, 5, 6, 7, 8
- Effects:
  - **aoe damage** (target: nearby_enemies)
    - radius: 225
    - min damage: 8
    - max damage: 19
    - max targets: 20
    - refund if none: no

### Resistance

15-100% chance for enemy ultimate immunity.

- Trigger: On spawn · Max level: 8
- Chance per level (%): 15, 30, 45, 60, 70, 80, 90, 100
- Effects:
  - **ultimate immunity** (target: self)

### Shadow strike

5-15% on hit: poison target for 4 dmg/s over 4s.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 5, 7, 9, 11, 12, 13, 14, 15
- Effects:
  - **burn dot** (target: victim)
    - duration: 4
    - damage per tick: 4
    - interval: 1
    - ignore burn immunity: yes

### Restoration

Restore health below 175 HP (stronger at low HP).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 35, 32, 30, 28, 26, 24, 22, 20
- Implemented by custom handler `warden_restoration`; exact values are defined in code, see the description above.

---

Values generated from the bundled race config (`warden.json`), wcs2 v2.0.0. Server admins may override them in their own config.
