# Blood Mage

A blood mage filled with magical powers

Required total level: 30 · Max race level: 30 · Skills: 5 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Phoenix

15-90% chance to revive the first fallen teammate.

- Trigger: On spawn · Max level: 6
- Chance per level (%): 15, 30, 45, 60, 75, 90
- Implemented by custom handler `blood_mage_phoenix`; exact values are defined in code, see the description above.

### Banish

10% chance on hit to blind/distort enemy for 1-3s.

- Trigger: On hit (attacker) · Max level: 6
- Chance per level (%): 10
- Effects:
  - **fade** (target: victim)
    - duration per level: 1, 1.4, 1.8, 2.2, 2.6, 3
    - hold ratio: 0.7

### Siphon mana

8% chance on hit to steal $50-$175 from enemies.

- Trigger: On hit (attacker) · Max level: 6
- Chance per level (%): 8
- Effects:
  - **steal cash** (target: victim)
    - amount per level: 50, 75, 100, 125, 150, 175

### Flame strike

5-15% chance on hit to ignite enemy for 3s.

- Trigger: On hit (attacker) · Max level: 6
- Chance per level (%): 5, 7, 9, 11, 13, 15
- Effects:
  - **burn dot** (target: victim)
    - duration: 3
    - damage per tick: 4
    - interval: 0.5

### Curing ritual

Spend $100 to heal 15-25 HP (usable <= 175 HP).

- Trigger: Ultimate (key bind) · Max level: 6 · Required race level: 8
- Cooldown per level (s): 15, 14, 13, 12, 11, 10
- Effects:
  - **cash to health** (target: self)
    - amount per level: 15, 17, 19, 21, 23, 25
    - cost: 100
    - max hp threshold: 175

---

Values generated from the bundled race config (`blood_mage.json`), wcs2 v2.0.0. Server admins may override them in their own config.
