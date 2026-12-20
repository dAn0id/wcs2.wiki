# Human Alliance

A human from the alliance stronghold Stormwind

Required total level: 0 · Max race level: 1200 · Skills: 4 · Categories: Standard races, All races · Author: Kryptonite & Manifest

## Skills

### Invisibility

Become 10-45% invisible on spawn.

- Trigger: On spawn · Max level: 8
- Effects:
  - **invisibility** (target: self), delay 0.5s
    - alpha per level: 230, 217, 204, 191, 179, 166, 153, 140

### Devotion aura

Gain +15-50 bonus health on spawn.

- Trigger: On spawn · Max level: 8
- Effects:
  - **health** (target: self)
    - amount per level: 15, 20, 25, 30, 35, 40, 45, 50
    - mode: add
    - update max health: yes

### Bash

5-15% chance on hit to freeze enemy for 1s.

- Trigger: On hit (attacker) · Max level: 8
- Chance per level (%): 5, 7, 9, 11, 12, 13, 14, 15
- Effects:
  - **freeze** (target: victim)
    - duration: 1
    - prevent stack: yes

### Teleport

Teleport to your crosshair (6-2.5s cooldown).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 6, 5.5, 5, 4.5, 4, 3.5, 3, 2.5
- Effects:
  - **teleport** (target: self)
    - range per level: 2000, 2200, 2500, 3000, 3500, 4000, 4500, 5000
    - mode: safe
    - push factor: 1.8

---

Values generated from the bundled race config (`human_alliance.json`), wcs2 v2.0.0. Server admins may override them in their own config.
