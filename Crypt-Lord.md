# Crypt Lord

Once the mighty kings of the subterranean spider kingdom of Azjol-Nerub

Required total level: 30 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Impale

5-15% chance on hit to launch & shake the enemy.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 5, 7, 9, 11, 12, 13, 14, 15
- Effects:
  - **push** (target: victim)
    - vx: 0
    - vy: 0
    - vz: 520
    - additive: yes

### Spiked carapace

Absorb 5-20% incoming damage & reflect 3-7 damage.

- Trigger: On spawn · Max level: 8
- Effects:
  - **damage absorb** (target: self)
    - absorb per level: 0.05, 0.08, 0.1, 0.12, 0.14, 0.16, 0.18, 0.2
    - mirror min: 3
    - mirror max: 7

### Shadow strike

5-15% chance on hit for +12-17 extra damage.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 5, 7, 9, 11, 12, 13, 14, 15
- Effects:
  - **bonus damage** (target: victim)
    - min damage: 12
    - max damage: 17

### Locust swarm

35 dmg to random enemy; +35 HP & +5-40 armor (cap 225).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 25, 22, 20, 19, 18, 17, 16, 15
- Effects:
  - **random enemy drain** (target: self)
    - armor per level: 5, 10, 15, 20, 25, 30, 35, 40
    - damage: 35
    - heal: 35
    - health cap: 225
    - armor cap: 250

---

Values generated from the bundled race config (`crypt_lord.json`), wcs2 v2.0.0. Server admins may override them in their own config.
