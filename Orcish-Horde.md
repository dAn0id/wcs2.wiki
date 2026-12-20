# Orcish Horde

Fighting for survival in their adopted world

Required total level: 0 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Critical strike

10% chance on hit for 5-8 to 20-25 bonus dmg.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 10
- Effects:
  - **bonus damage** (target: victim)
    - min damage per level: 5, 8, 11, 14, 17, 19, 20, 20
    - max damage per level: 8, 11, 14, 17, 20, 22, 23, 25

### Critical grenade

HE grenades deal +10-20 to 45-55 extra damage.

- Trigger: On hit (attacker) · Max level: 8 · Weapons: weapon_hegrenade
- Effects:
  - **bonus damage** (target: victim)
    - min damage per level: 10, 15, 20, 25, 30, 35, 40, 45
    - max damage per level: 20, 25, 30, 35, 40, 45, 50, 55

### Reincarnation

15-35% chance to respawn where you died.

- Trigger: On death · Max level: 8
- Chance per level (%): 15, 20, 24, 27, 30, 32, 34, 35
- Effects:
  - **respawn** (target: self)
    - restore weapons: no
    - countdown: yes

### Chain lightning

Chain lightning zaps 2-4 enemies (450-800u range, 280-420u jump) for 38 dmg (-15% per jump).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 15
- Effects:
  - **chain lightning** (target: enemy)
    - range per level: 450, 500, 550, 600, 650, 700, 750, 800
    - jump radius per level: 280, 300, 320, 340, 360, 380, 400, 420
    - max jumps per level: 2, 2, 2, 3, 3, 3, 4, 4
    - damage: 38
    - damage decay: 0.85

---

Values generated from the bundled race config (`orcish_horde.json`), wcs2 v2.0.0. Server admins may override them in their own config.
