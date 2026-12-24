# Skill Primitives Reference (72 Built-In)

Every `action` entry inside a skill's `actions[]` array (or race-level `spawn_actions`, `death_actions`, `round_start_actions`, `round_end_actions`) selects one of the **72 built-in primitives** via `"type": "<primitive>"`.

See [Creating Custom Races](Creating-Custom-Races) for how `level_values`, `params`, `trigger`, `target`, and message placeholders work.

---

## Health, Defense & Passive Buffs (27)

| `type` | Description | Key `level_values` / `params` |
| --- | --- | --- |
| `health` | Add or set HP (supports penalties via negative `amount`) | `amount`, `mode` (`"add"` \| `"set"`), `max_cap` (`0` = none), `min_hp` (`1`), `update_max_health` (`true`), `message` |
| `armor` | Add or set armor (keeps bonus pools above vanilla 100 up to engine clamp `250`; positive `"add"` preserves higher existing armor if already above `max_cap`) | `amount`, `mode` (`"add"` \| `"set"`, default `"add"`), `max_cap` (`0` = engine clamp `250`), `helmet` (`false`), `message` |
| `regen` | Periodic self or team-aura health regeneration | `amount` or `min_heal` + `max_heal`, `interval` or `min_interval` + `max_interval`, `max_cap` (`0` = capture current HP on start), `radius` (`0` = self only, `>0` = self + allies), `tag` |
| `aura` | Moving player-centered aura (`burn`, `poison`, `freeze`, `heal`, or `slow` with exact personal-speed restore) targeting `self`, `team`, or `enemy` with periodic ground ripple FX | `effect` (`"burn"` \| `"poison"` \| `"freeze"` \| `"heal"` \| `"slow"`), `radius` (`220`), `value` (or `damage`/`amount`/`freeze_duration`/`slow_factor`), `chance` (`100`), `interval` (`1.0`), `duration` (`0` = full round), `include_self` (`true`), `overheal` (`false`), `particle`, `particle_interval` (`3.0`), `particle_duration` (`2.5`), `message` |
| `evasion` | Passive (round) or timed dodge chance (`0–100%`) | `chance`, `mode` (`"set"` \| `"add"` — `"add"` stacks onto base evasion up to 85%), `duration` (`0` = full round), `warn_before_end`, `message`, `center_message`, `fading_message`, `ended_message` |
| `damage_absorb` | Passive incoming damage reduction (`0.0–0.95`) + optional mirror damage | `absorb`, `mirror_min`, `mirror_max`, `reflect_label` (`"Spiked Carapace"`), `message` |
| `ultimate_immunity` | Grants immunity to enemy ultimates for the round | `message` |
| `burn_immunity` | Grants immunity to burn and fire damage (including own & enemy Molotov/Incendiary flames, `burn_dot`, and burn auras) for the round | `message` |
| `freeze_immunity` | Grants immunity to freeze effects (`freeze`, `aoe_freeze`, and freeze auras) for the round | `message` |
| `silent_footsteps` | Mutes player footsteps and movement sounds until death/round end | `message` |
| `fall_dmg_immunity` | Grants full immunity to fall damage until death/round end | `message` |
| `archon` | Timed Archon transformation (dark model tint + glowing outline + damage, speed, absorb, fire-rate, infinite ammo, temporary bonus HP, scale & AoE activation blast) | `duration` (`6.0`), `damage_multiplier` (`1.35`), `speed_multiplier` (`1.25`), `damage_absorb` (`0.30`), `attack_speed` (`1.20`), `infinite_ammo_chance` (`100`), `bonus_hp` (`40`), `temporary_bonus_hp` (`true`), `scale` (`1.12`), `blast_damage` (`25`), `blast_radius` (`220`), `respect_immunity` (`true`), `model_color` (`[15,10,25,255]`), `glow_color` (`[170,0,255]`), `fade_color`, `sound`, `message`, `ended_message` |
| `invisibility` | Sets render opacity (`alpha` `0–255` or `percent` `0–100%`) on player pawn, weapons & wearables (preserves stronger existing invisibility) | `alpha` or `percent`, `r`, `g`, `b`, `duration` (`0` = full round), `message` |
| `speed` | Sets, adds, or multiplies movement speed modifier (permanent or timed slow/sprint; `"multiply"` restores exact personal speed on expiry) | `value`, `mode` (`"set"` \| `"add"` \| `"multiply"`), `duration` (`0` = full round), `source`, `prevent_stack_key` (e.g. `"is_slowed"`), `message`, `victim_message` |
| `gravity` | Sets, reduces, or multiplies gravity scale (`0.1–2.0`, re-applied after ladders) | `value`, `mode` (`"set"` \| `"subtract"` \| `"multiply"`), `duration`, `source`, `message` |
| `longjump` | Boosts horizontal jump velocity (`0.1–2.5` clamped for CS2 physics) | `multiplier`, `mode` (`"add"` \| `"set"`), `message` |
| `set_ultimate_cooldown` | Sets an initial cooldown on the race's ultimate (typically in `spawn_actions`) | `seconds` |
| `give_levels` | Grants instant race levels (fixed or weighted bonus roll) | `levels`, `bonus_chance` (`0–100`), `bonus_levels`, `message` |
| `give_xp` | Awards instant race XP to a connected player (alive or dead) | `amount` (`50`), `reason`, `message` |
| `player_scale` | Scales player model size (`0.4–2.0x`; resets to `1.0x` on death/round end) | `scale` (`0.8`), `duration` (`0` = full round), `message` |
| `infinite_ammo` | Chance on each fired bullet to refund the round into `Clip1` (guns only) | `chance` (`0–100`, default `50`), `duration` (`0` = full round), `message` |
| `attack_speed` | Boosts weapon fire rate (`1.0–2.5x`, permanent until death/reset or timed) | `multiplier` (`1.25`), `duration` (`0` = full round), `message` |
| `no_recoil` | Suppresses weapon recoil/aim punch until death/reset or for a timed duration | `duration` (`0` = full round), `message` |
| `headshot_block` | Grants consumable headshot-block charges that negate incoming headshots one by one | `charges` (`1`), `message` |
| `cleanse` | Clear active harmful WCS effects. Clear freeze, temporary slows, burns and poison ticks. Leaving an active cloud or aura prevents reapplication. |  |
| `energy_shield` | Absorb enemy and skill damage before armor. One shield at a time. Recasting replaces the old shield. Set regeneration to zero for a finite barrier. | `capacity`, `regen_delay`, `regen_per_second`, `duration` |
| `damage_resistance` | Resist one type of skill damage. Use on spawn for passive resistance or set a duration for a temporary shield. Only the strongest active resistance per type applies. | `damage_type`, `resistance`, `duration` |

---

## Combat, Damage & Economy (17)

| `type` | Description | Key `level_values` / `params` |
| --- | --- | --- |
| `bonus_damage` | Deals extra flat or random `[min, max]` damage on hit | `damage` or `min_damage` + `max_damage`, `ignore_armor` (`false`), `weapon_hint`, `center_message`, `victim_message` |
| `reflect_damage` | Reflects damage back to the attacker on `PlayerVictim` | `damage` or `min_damage` + `max_damage`, `ignore_armor` (`false`), `center_message`, `attacker_message` |
| `vampiric` | Heals attacker on hit (flat, random range, or `%` of damage dealt) up to a health cap | `amount` or `min_heal` + `max_heal` or `percent` + `damage_cap` (`150`), `max_cap` (`260`), `weapon_only` (`false`), `cap_to_max_health` (`false`), `center_message`, `cap_message` |
| `aoe_damage` | Deals damage to nearby enemies around caster or victim (Chain Lightning, Fan of Knives, Suicide Bomb, Exploding Palm) | `center` (`"self"` \| `"victim"`), `radius`, `damage` or `min_damage` + `max_damage`, `max_targets` (`20`), `respect_immunity` (`true`), `refund_if_none`, `draw_beams`, `draw_rings`, `beam_color` (`[r,g,b]`), `ring_color`, `weapon_hint`, `sound`, `center_message`, `target_message` |
| `burn_dot` | Periodic burn/poison damage-over-time ticks attributed to attacker | `duration`, `damage_per_tick`, `interval`, `prevent_stack_key` (e.g. `"is_burning"`), `ignore_burn_immunity` (`false`), `weapon_hint` (`"inferno"`), `color` (`[r,g,b]`), `attacker_message`, `victim_message` |
| `steal_cash` | Steals cash from victim (clamped to victim's balance) and gives to attacker | `amount`, `attacker_message`, `victim_message` |
| `cash_to_health` | Spends cash to heal self if HP is at/below threshold (refunds cooldown if invalid) | `amount`, `cost` (`100`), `max_hp_threshold` (`175`) |
| `random_enemy_drain` | Strikes a random alive non-immune enemy for damage, healing caster + granting armor | `damage`, `heal`, `health_cap` (`225`), `armor`, `armor_cap` (`250`) |
| `cheat_death` | Prevents a lethal hit on `PlayerVictim`, leaving owner at `survive_hp` + brief invuln | `survive_hp` (`1`), `chance`, `invuln_duration` (`0.35`), `max_per_round` (`1`, `0` = unlimited), `message` |
| `splash_damage` | Deals `%` of hit damage to nearby enemies around `victim` (excludes primary victim) | `percent` (`35`), `radius` (`200`), `min_damage` (`1`), `max_damage` (`0` = uncapped), `falloff` (`false`), `weapon_hint`, `ring_color` |
| `aim_explosion` | Detonates a fiery AoE blast beneath the enemy in your crosshair with linear falloff (refunds cooldown if none in crosshair/LOS) | `damage` (`60`), `min_damage` (`10`), `radius` (`220`), `max_distance` (`1500`), `aim_cone_degrees` (`8.0`), `require_los` (`true`), `impact_particle_1`, `impact_particle_2`, `sound`, `message` |
| `chain_lightning` | Arcs lightning to an initial target (victim or crosshair/nearest enemy) and jumps hop-to-hop across unvisited nearby enemies with decaying damage & chest beams | `damage` (`25`), `max_jumps` (`1–8`, default `3`), `jump_radius` (`350`), `damage_decay` (`0.1–1.0`, default `0.80`), `range` (`1200`), `ignore_armor` (`false`), `respect_immunity` (`true`), `color` (`[80,180,255]`), `sound`, `message` |
| `soul_harvest` | Siphons up to `max_stacks` nearest valid non-immune enemies within `radius`, dealing optional damage per target and granting stack-scaled temporary HP (clamped `>= 1 HP` on rollback), bonus damage, and bonus speed (refunds cooldown if 0 enemies in range) | `radius` (`400`, `100–1200`), `max_stacks` (`5`, `1–10`), `damage` (`15`, `0–150`), `duration` (`6.0`, `1.0–20.0`), `hp_per_stack` (`15`, `0–50`), `damage_bonus_per_stack` (`0.06`, `0–0.5`), `speed_bonus_per_stack` (`0.05`, `0–0.3`), `ignore_armor` (`false`), `respect_immunity` (`true`), `color` (`"140,255,100"` RGB), `sound`, `message` |
| `elemental_weapon` | Add typed damage to bullet hits. Use on PlayerAttacker. Applies to bullets only. Chance is configured on the skill. | `damage`, `below_hp`, `damage_type`, `ignore_armor` |
| `ground_slam` | Jump and slam the ground, launching enemies on landing. Cast while grounded. Impact follows the caster. Damage falls linearly to 25% at the edge. | `radius`, `damage`, `force`, `shake_duration`, `respect_immunity`, `cast_message`, `miss_message`, `damage_type`, `ignore_armor` |
| `bounty_contract` | Multiply the enemy weapon kill reward. Use on PlayerKill for weapon kills. Respects the server money cap. | `multiplier` |
| `pickpocket` | Steal cash on weapon hits. Use on PlayerAttacker. Victim losses are shared across attackers for the round. | `amount`, `cooldown`, `victim_limit` |

---

## Control, Teleport & Respawn (16)

| `type` | Description | Key `level_values` / `params` |
| --- | --- | --- |
| `freeze` | Immobilizes (`MOVETYPE_NONE`) a single target for `duration` | `duration`, `prevent_stack` (`true`), `center_message`, `victim_message` |
| `aoe_freeze` | Freezes all alive non-immune enemies within `radius` + optional cold/blast `damage` (refunds cooldown if none affected) | `radius`, `duration`, `damage` (`0`), `ignore_armor` (`false`), `max_targets` (`20`), `respect_immunity` (`true`), `draw_caster_ring`, `beam_color`, `ring_color`, `immunity_label`, `no_targets_message`, `message`, `victim_message`, `sound` |
| `push` | Applies velocity impulse to target (e.g. upward launch) | `vx`, `vy`, `vz` (`520`), `additive` (`true`) |
| `shake` | Sends a CS2 `Shake` screen shake to target | `amplitude` (`15`), `frequency` (`13`), `duration` (`3.0`), `attacker_message`, `victim_message` |
| `fade` | Sends a CS2 `Fade` screen tint + optional shake (disorient/banish effect) | `r`, `g`, `b`, `a` (or `color: [r,g,b,a]`), `duration`, `hold_ratio` (`0.7`), `shake_amplitude`, `shake_frequency`, `attacker_message`, `victim_message` |
| `teleport` | Safe hull-traced crosshair teleport (or velocity push mode); refunds cooldown if blocked | `range` (`1200`), `mode` (`"safe"` \| `"push"`), `push_factor` (`1.8`), `sound`, `effect_preset` ([`human_rift` in safe mode](Human-Alliance#human-rift)) |
| `teleport_dash` | Dash-style velocity launch along aim angles with sound + electric/distort particles | `force` (`200–2500`, default `1000`), `z_boost` (`150`), `sound` (`"UIPanorama.equip_musicKit"`), `sound_volume` (`0.5`), `particle_count` (`2`), `glow_particle`, `glow_duration` (`3.0`), `distort_particle`, `distort_duration` (`2.0`) |
| `air_dash` | Passive midair double-jump directional dash (WASD + Jump in air after jumping off ground) | `force` (`200–2500`, default `800`), `cooldown` (`4.0`), `min_z` (`0.275`), `air_delay` (`0.12`), `duration` (`0` = full round), `sound` (`"Default.WalkJump"`), `sound_volume` (`0.5`), `message` |
| `respawn` | Delayed self-respawn on `PlayerDeath` with countdown (guarded against round end) | `delay` (`3.0`), `at_death_origin` (`true`), `restore_weapons` (`false`), `countdown` (`true`), `ring_color` |
| `revive_teammate` | Revives 1+ random dead teammates at team spawn or caster (refunds cooldown if none dead) | `count` (`1`), `at_caster` (`false`), `health` (`0` = default 100 HP) |
| `rewind` | Rewinds player back in time (`0.5–12s` history) via safe teleport + optional HP restore (refunds cooldown if blocked/no history) | `seconds` (`3.0`), `restore_health` (`true`), `only_higher_health` (`true`), `max_health_restore` (`0`), `beam_color`, `fade_color`, `sound`, `message` |
| `vortex` | Gravity pull / black hole pulling nearby non-immune enemies toward crosshair or self (instant or multi-pulse) | `mode` (`"crosshair"` \| `"self"`), `radius` (`300`), `force` (`550`), `z_lift` (`180`), `duration` (`0` = instant, `>0` = pulsing), `interval` (`0.25`), `damage` (`0`), `max_distance` (`1400`), `respect_immunity` (`true`), `ring_color`, `particle`, `sound`, `message` |
| `shadow_step` | Safely teleports behind the aimed enemy in crosshair cone & faces their back (with wall flank fallbacks) | `max_distance` (`1500`), `aim_cone_degrees` (`12.0`), `back_distance` (`64`), `require_los` (`true`), `respect_immunity` (`true`), `beam_color`, `sound`, `message`, `victim_message` |
| `swap_position` | Exchanges world positions (and optionally view angles) with the victim or crosshair-aimed enemy using safe teleportation & rollback if blocked | `range` (`1200`), `aim_cone_degrees` (`15.0`), `require_los` (`true`), `swap_angles` (`false`), `respect_immunity` (`true`), `color` (`[180,100,255]`), `sound`, `message`, `victim_message` |
| `hex_chicken` | Polymorphs a victim or crosshair-aimed enemy into a chicken for `duration` with optional knife-only lock and incoming damage amplification (skips already-hexed targets; restores real agent model on expiry/death/disconnect) | `duration` (`2.5`, `0.5–8.0`), `range` (`1000`, `100–5000`), `damage_amp` (`1.2`, `1.0–3.0`), `aim_cone_degrees` (`15.0`, `2.0–45.0`), `knife_only` (`true`), `require_los` (`true`), `respect_immunity` (`true`), `model` (`"models/chicken/chicken.vmdl"`), `color` (`"180,90,255"` RGB), `sound`, `message`, `victim_message` |
| `spirit_walk` | Phases the caster into a spectral state with boosted speed, low render alpha, tint fade, GodMode invulnerability, and NoBlock collision, with optional early cancellation on attack | `duration` (`2.5`, `0.5–8.0`), `speed_multiplier` (`1.45`, `1.0–2.5`), `alpha` (`25`, `0–255`), `break_on_attack` (`true`), `color` (`"80,220,255"` RGB), `sound`, `message` |

---

## Weapons & Visual/Audio Effects (12)

| `type` | Description | Key `level_values` / `params` |
| --- | --- | --- |
| `give_weapon` | Gives one or more CS2 weapons (with optional primary/secondary strip first) | `weapon` or `weapons` (`string[]`), `strip_primary` (`false`), `strip_secondary` (`false`), `message` |
| `drop_weapon` | Forces target to drop their primary (or active) weapon | `primary_only` (`true`), `attacker_message`, `victim_message` |
| `set_clip_ammo` | Overrides active/matching weapon magazine clip and/or reserve ammo | `weapon` (e.g. `"weapon_p250"` or `"secondary"`), `clip`, `reserve`, or `clip_multiplier` with `persist_on_reload`. CS2 handles spare magazines. |
| `instant_restock` | Grants/restocks a weapon on a repeating interval (or one-shot if `interval <= 0`) for self or teammates | `weapon` (`"weapon_hegrenade"`), `interval` (`10`, `<=0` = one-shot), `duration` (`0` = full round), `only_if_missing` (`true`), `immediate` (`true`), `max_grants` (`0` = unlimited), `radius` (`300`, for `nearby_teammates`), `message` |
| `explosive_molotov` | Turns thrown Molotov/Incendiary grenades into high-speed exploding Fireballs with linear AoE falloff & fire trail/impact particles | `damage` (`80`), `radius` (`250`), `speed` (`1800`, `0` = normal grenade arc), `duration` (`0` = full round), `min_damage` (`5`), `include_incendiary` (`true`), `fireball_visuals` (`true`), `message` |
| `poison_smoke` | Turns thrown Smoke Grenades into tinted volumetric toxic clouds dealing periodic AoE poison damage with optional screen fade & slow | `damage` / `damage_per_tick` (`5.0`), `interval` (`0.5`), `radius` (`150`), `color` (`"40,220,60"` RGB), `ignore_armor` (`false`), `can_kill` (`true`), `fade` (`true`), `slow_amount` (`0.0`, `0–0.75`), `affect_self` (`false`), `hit_allies` (`false`), `duration` (`0` = until death/reset), `max_cloud_duration` (`22`, `3–30s`), `message` |
| `decoy_teleport` | Turns thrown Decoy Grenades (passive on `PlayerSpawn` or timed via `duration`) into safe hull-traced teleports on landing (`EventDecoyStarted`) or detonation (`EventDecoyDetonate`) with beam VFX and optional decoy removal | `trigger_on` (`"land"` \| `"detonate"`), `remove_decoy` (`true`), `max_distance` (`2500`, `0` = unlimited, up to `10000`), `color` (`"160,100,255"` RGB), `sound`, `duration` (`0` = until death/reset), `message` |
| `beam` | Draws a colored `CBeam` line or jagged 3D lightning bolt between two players | `from` (`"attacker"`), `to` (`"victim"`), `style` (`"straight"` \| `"lightning"`), `segments` (`2–10`, default `5`, lightning), `jitter` (`0–80`, default `22`, lightning), `r`, `g`, `b` (or `color`), `width`, `duration`, `z_offset` |
| `beam_ring` | Draws stacked `CBeam` rings or 3D geometric formations around a player | `style` (`"ring"` \| `"shockwave"` \| `"helix"` \| `"cage"` \| `"pillar"`), `radius`, `end_radius` (shockwave, default `radius * 2`), `waves` (`1–6`, default `3`, shockwave), `height` (`20–260`, default `85`, helix/cage/pillar), `pillars` (`3–12`, default `6`, cage/pillar), `secondary_color` (helix), `r`, `g`, `b` (or `color`), `width`, `duration`, `z_offset`, `count` (`1–6`, ring), `z_step` (ring) |
| `sound` | Plays a CS2 sound event for a player or all players (`target: "all"`) | `sound_event` |
| `message` | Prints a formatted chat or center-screen message | `text`, `center` (`false`) |
| `skill_fx` | Play a Workshop effect on a player. Add a cosmetic effect to another action. Select self, victim or attacker. Damage, status and cooldowns come from the skill. | `effect` |
