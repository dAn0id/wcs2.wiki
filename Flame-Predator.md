# Flame Predator

Hunting down his prey to kill it for the fun

Required total level: 300 · Max race level: 30 · Skills: 6 · Categories: Standard races, Knife races, All races · Author: Kryptonite, Fast.Food & Manifest

**Allowed weapons:** weapon_knife, weapon_hegrenade, weapon_flashbang, weapon_smokegrenade, weapon_molotov, weapon_incgrenade, weapon_decoy, weapon_c4

## Skills

### Berserk (You will need it)

Gain +20-60% movement speed and +10-50 HP.

- Trigger: On spawn · Max level: 5
- Effects:
  - **speed** (target: self)
    - value per level: 0.2, 0.3, 0.4, 0.5, 0.6
    - mode: add
  - **health** (target: self)
    - amount per level: 10, 20, 30, 40, 50
    - mode: add
    - update max health: yes

### Cloak of Invisibility

Become 10-52% invisible on spawn.

- Trigger: On spawn · Max level: 5
- Effects:
  - **invisibility** (target: self), delay 0.5s
    - alpha per level: 230, 204, 171, 133, 122

### Levitation

Reduces your gravity by 30-70%.

- Trigger: On spawn · Max level: 5
- Effects:
  - **gravity** (target: self), delay 0.2s
    - value per level: 0.3, 0.4, 0.5, 0.6, 0.7
    - mode: subtract

### Claw Attack

5-15% chance on knife hit to drop enemy's primary.

- Trigger: On hit (attacker) · Max level: 5 · Weapons: weapon_knife
- Chance per level (%): 5, 8, 10, 13, 15
- Effects:
  - **drop weapon** (target: victim)
    - primary only: yes

### Burning Blade

Knife hits deal +8-35 bonus fire damage.

- Trigger: On hit (attacker) · Max level: 5 · Weapons: weapon_knife
- Effects:
  - **bonus damage** (target: victim)
    - damage per level: 8, 16, 21, 28, 35

### Burning Inferno

50% chance on death to explode for 90-135 AoE dmg.

- Trigger: On death · Max level: 5 · Required race level: 8
- Chance per level (%): 50
- Effects:
  - **aoe damage** (target: nearby_enemies)
    - damage per level: 90, 100, 110, 120, 135
    - radius: 255
    - max targets: 20
    - refund if none: no

---

Values generated from the bundled race config (`flame_predator.json`), wcs2 v2.0.0. Server admins may override them in their own config.
