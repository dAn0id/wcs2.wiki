# Trickster

Elusive illusionist — blinks to thrown decoys, steps behind targets on hit, fades into mirage stealth, and swaps places while locking onto the victim.

Required total level: 75 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Decoy Blink (Ability)

Equips a Decoy Grenade and teleports you where it lands (900-2000u, 24-14s CD).

- Trigger: Ability (key bind) · Max level: 8
- Cooldown per level (s): 24, 22.6, 21.1, 19.7, 18.3, 16.9, 15.4, 14
- Effects:
  - **give weapon** (target: self)
    - weapon: weapon_decoy
  - **decoy teleport** (target: self)
    - max distance per level: 900, 1050, 1200, 1350, 1500, 1650, 1825, 2000
    - duration per level: 10, 10.5, 11, 11.5, 12, 12.5, 13, 14
    - trigger on: land

### Shadow Step

8-22% chance on hit to step behind your aimed target (500-1050u, LOS required).

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 8, 10, 12, 14, 16, 18, 20, 22
- Effects:
  - **shadow step** (target: self)
    - max distance per level: 500, 575, 650, 725, 800, 875, 950, 1050
    - back distance: 64
    - aim cone degrees: 15
    - require los: yes

### Mirage Veil

Cloaks you in partial stealth on spawn (alpha 230-125).

- Trigger: On spawn · Max level: 8
- Effects:
  - **invisibility** (target: self), delay 0.5s
    - alpha per level: 230, 215, 200, 185, 170, 155, 140, 125

### Position Swap (Ultimate)

Swap places with the enemy in your crosshair (750-1450u, 26-12s CD) and face them immediately.

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 26, 24, 22, 20, 18, 16, 14, 12
- Effects:
  - **swap position** (target: victim)
    - range per level: 750, 850, 950, 1050, 1150, 1250, 1350, 1450
    - aim cone degrees: 15
    - require los: yes
    - swap angles: no
    - face target: yes

---

Values generated from the bundled race config (`trickster.json`), wcs2 v2.0.0. Server admins may override them in their own config.
