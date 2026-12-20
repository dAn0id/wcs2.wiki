# Field Medic

Resilient combat support — bonus health and armor, timed self-dressing heal, reactive sprint under fire, and a Mass Resurrection ultimate.

Required total level: 50 · Max race level: 32 · Skills: 4 · Categories: Standard races, All races · Author: dAn!EL

## Skills

### Triage

Grants +5-25 bonus HP (cap 125) and +0-35 bonus armor (cap 135, no helmet) on spawn.

- Trigger: On spawn · Max level: 8
- Effects:
  - **health** (target: self)
    - amount per level: 5, 8, 11, 14, 17, 20, 23, 25
    - mode: add
    - max cap: 125
    - update max health: yes
  - **armor** (target: self)
    - amount per level: 0, 5, 10, 15, 20, 25, 30, 35
    - mode: add
    - max cap: 135
    - helmet: no

### Field Dressing (Ability)

Self-heal 2-6 HP/s for 4-8s (8-48 total HP, 30-16s CD).

- Trigger: Ability (key bind) · Max level: 8
- Cooldown per level (s): 30, 28, 26, 24, 22, 20, 18, 16
- Effects:
  - **regen** (target: self)
    - amount per level: 2, 2, 3, 3, 4, 4, 5, 6
    - duration per level: 4, 4, 5, 5, 6, 6, 7, 8
    - interval: 1
    - max cap: 0

### Combat Medic

10-24% chance when hit to sprint at +15-35% speed for 2.0-3.5s (20-12s CD).

- Trigger: When hit (victim) · Max level: 8
- Chance per level (%): 10, 12, 14, 16, 18, 20, 22, 24
- Cooldown per level (s): 20, 18.9, 17.7, 16.6, 15.4, 14.3, 13.1, 12
- Effects:
  - **speed** (target: self)
    - value per level: 1.15, 1.18, 1.21, 1.24, 1.27, 1.3, 1.33, 1.35
    - duration per level: 2, 2.2, 2.4, 2.6, 2.8, 3, 3.2, 3.5
    - mode: set

### Mass Resurrection (Ultimate)

Revives 1-3 dead teammates at spawn with 40-75 HP (90-55s CD; disabled in FFA).

- Trigger: Ultimate (key bind) · Max level: 8 · Required race level: 8
- Cooldown per level (s): 90, 85, 80, 75, 70, 65, 60, 55
- Effects:
  - **revive teammate** (target: self)
    - count per level: 1, 1, 1, 1, 2, 2, 2, 3
    - health per level: 40, 45, 50, 55, 60, 65, 70, 75
    - at caster: no

---

Values generated from the bundled race config (`field_medic.json`), wcs2 v2.0.0. Server admins may override them in their own config.
