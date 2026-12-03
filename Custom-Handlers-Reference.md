# Custom Handlers Reference (6 Built-In)

For bespoke multi-state mechanics that go beyond single primitives, set `"custom_handler": "<key>"` on a skill (or on the race itself for handlers that track cross-skill / lifecycle state).

When `custom_handler` is set on a skill, the handler executes **instead of** the skill's `actions[]` array and reads any optional tuning values from `actions[0]`'s `level_values` / `params`.

| `custom_handler` Key | Attach To | Behavior & Optional `actions[0]` Tuning |
| --- | --- | --- |
| `archmage_lift_off` | `PlayerUltimate` skill | Human-only toggleable jetpack flight: toggle ON enables jetpack + grants `bonus_hp` and refunds cooldown; toggle OFF disables jetpack, subtracts `bonus_hp` (min 1 HP), and applies cooldown. Optional `level_values.bonus_hp` (default `[5, 9, 12, 15, 18, 20]`). |
| `blood_mage_phoenix` | `PlayerSpawn` skill | Once per round rolls `skill.chances` (default `[15, 30, 45, 60, 75, 90]`) to add a revival charge to the team's Phoenix pool; automatically resurrects the first dying teammate after 3s (or self-revives at death origin in FFA). |
| `shadow_hunter_ward` | Race + `PlayerAbility` skill | Grants `charges` (default `3`) Serpent Wards per round. Placing a ward pulses `damage` every 1s to enemies within `radius`, slows them by `-30%` while inside, and draws team-colored pillar + ground ring visuals. Optional `level_values.{duration, damage, radius}` & `params.charges`. |
| `warden_restoration` | `PlayerUltimate` skill | Missing-HP scaling self-heal (16 HP brackets; heals more the lower your HP, capped at 100 HP when cast below 10 HP). Refuses & refunds cooldown if current HP `>= 175`. |
| `succubus_skulls` | Race + skills (`head_hunter`, `incantation`, `transformation`) | Persistent 0–5 skull stack across rounds (33% chance to lose 1 on death). Attacker skill deals `9–15` bonus dmg & gains a skull; spawn skill grants `+$150` cash & `+10` HP per skull; ultimate spends 1 skull for low gravity (`gravity`, default `0.50`), `+25` HP (`bonus_hp`, `health_cap: 200`), and `+0.25` speed (`bonus_speed`, `speed_cap: 2.0`). |
| `defiladed_destructor` | Race + `PlayerUltimate` skill | On spawn: disguises player as the configured barrel prop (`default_barrel_model` in `wcs.json`), restricts weapons to P250/knife/C4, grants a 250-clip / 0-reserve P250, and applies `-60` HP. On ultimate: spawns physics oil barrels in front of aim (stopping safely at walls/props, cleaned up on round end). Optional `params`: `max_props` (`10`), `model`, `explosive` (`true`), `explosion_damage` (`90`), `explosion_radius` (`220`), `lifetime` (`60`). |

---

## Example: Attaching a Custom Handler

```jsonc
{
  "key": "lift_off",
  "name": "Lift Off",
  "description": "Toggle jetpack flight and gain bonus HP while airborne.",
  "trigger": "PlayerUltimate",
  "max_level": 6,
  "required_level": 6,
  "cooldowns": [15, 13, 11, 9, 7, 5],
  "custom_handler": "archmage_lift_off",
  "actions": [
    {
      "type": "message",
      "level_values": { "bonus_hp": [5, 9, 12, 15, 18, 20] }
    }
  ]
}
```
