# Shop Items

**WCS2** ships with **27 shop items** (`v3.6.2`), purchased with in-game CS2 cash (`$`).

All 27 default prices now fit within a $10,000 cash limit. Tome of Experience costs $3,000, Scroll of Respawn $8,000 and Rune of Wisdom $9,000. See the table below for purchase limits.

**Existing servers keep their active shop configuration.** To preserve customizations, merge the new costs from `defaults/configs/items.json` into `configs/items.json` and run `wcs_reload`. To replace the entire shop, back up your file first and run `wcs_sync_defaults items.json` after updating.

During warmup you can browse the shop. Purchases, gifts, rebuys and automatic purchases resume after warmup. Review `wcs_sync_defaults list` before applying changes.

- Open **`!shop`** or **`!shopmenu`**. Choose one of eight categories in the Panorama sidebar or classic submenus. Fully owned equipment disappears until you lose it. Instant items and partially filled stacks remain visible. Custom items without artwork use a fallback icon.
- Quick-buy directly from chat with **`!shop <item>`** (e.g. `!shop boots`, `!shop tome`, `!shop plate`).
- Re-purchase your previous non-instant items with **`!rebuy`** or enable **Auto-Buy on Spawn** inside `!shop` / `!settings`.
- Inspect all item descriptions with **`!shopinfo`** or inspect a single item's full details with **`!shopinfo <item>`**.
- Gift an item to a teammate with **`!gift`** (2-stage menu) or **`!gift <teammate> <item>`** when `shop_gift_enabled` is enabled in `configs/wcs.json` (max 1 gift per payer per round).

> **Duration rules:**
> - **Until Death** items persist across rounds as long as you stay alive and are eligible for `!rebuy` / Auto-Buy.
> - **Instant** items trigger immediately on purchase and are excluded from `!rebuy` / Auto-Buy.

---

## Health & Recovery

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Belt of Vitality** | `$1,800` | Until death | Alive | Max 1 | Regenerates +2 HP/s back to max health. | `belt_of_vitality` |
| **Gem of Life** | `$2,800` | Until death | Alive | Max 1 | +50 bonus max health until death. | `gem_of_life` |
| **Vampire Dagger** | `$2,200` | Until death | Alive | Max 1 | 50% chance to heal 15% of weapon dmg dealt. | `vampire_dagger` |
| **Scroll of Respawn** | `$8,000` | Until death | Alive | 1/round | Respawn once 2s after death (1x per round). | `scroll_of_respawn` |
| **Holy Water** | `$1,000` | Instant | Alive | 1/round | Instantly clear WCS burns, poison ticks, freeze and temporary slows. Areas can reapply them. | `holy_water` |

## Movement

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Boots of Speed** | `$2,700` | Until death | Alive | Max 1 | +25% movement speed until death. | `boots_of_speed` |
| **Sock of Feathers** | `$1,400` | Until death | Alive | Max 1 | Decreases your gravity by 50%. | `sock_of_feathers` |
| **Softlanding Boots** | `$800` | Until death | Alive | Max 1 | Immune to all fall damage until death. | `softlanding_boots` |

## Experience

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Rune of Wisdom** | `$9,000` | Instant | Alive or dead | No round limit | +1 level (33% chance for +2 levels). | `rune_of_wisdom` |
| **Tome of Experience** | `$3,000` | Instant | Alive or dead | 1/round | Instantly grants +120 XP (1x per round). | `tome_of_experience` |

## Stealth

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Amulet of the Cat** | `$3,500` | Until death | Alive | Max 1 | Silent footsteps until death. | `amulet_of_the_cat` |
| **Cloak of Shadows** | `$4,800` | Until death | Alive | Max 1 | 40% invisibility until death. | `cloak_of_shadows` |

## Defensive

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Talisman of Evasion** | `$3,800` | Until death | Alive | Max 1 | 20% chance to evade incoming attacks. | `talisman_of_evasion` |
| **Helm of Excellence** | `$3,600` | Until death | Alive | Max 1 | Blocks the first headshot taken (1x). | `helm_of_excellence` |
| **Stoneform Plate** | `$1,900` | Until death | Alive | Max 1 | +75 bonus armor & helmet, but -10% speed. | `stoneform_plate` |
| **Mirror Shield** | `$1,600` | Until death | Alive | Max 1 | 25% chance when hit to reflect 6-12 damage back to the attacker. | `mirror_shield` |
| **Arcane Barrier** | `$4,500` | Until death | Alive | 1/round | Absorb 40 damage. Recharge 10 points/s after 5s without a hit. | `arcane_barrier` |

## Offensive

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Orb of Frost** | `$2,600` | Until death | Alive | Max 1 | 35% chance on hit to slow enemy 30% for 2s. | `orb_of_frost` |
| **Extended Magazine** | `$2,000` | Until death | Alive | 1/round | +50% magazine size for primary & secondary weapons (persists across reloads until death). | `extended_magazine` |
| **Steady Grip** | `$3,200` | Instant | Alive | 1/round | Eliminates weapon recoil for 18 seconds (1 per round, instant activation while alive). | `steady_grip` |
| **Flaming Bullets** | `$3,500` | Until death | Alive | 1/round | Bullets deal 3 extra fire damage per hit until death. | `flaming_bullets` |
| **Berserker's Ring** | `$3,000` | Until death | Alive | 1/round | Below 30 HP, bullets deal 5 extra physical damage. | `berserkers_ring` |

## Resistances

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Antidote** | `$1,500` | Until death | Alive | 1/round | Reduce poison skill damage by 30% until death. | `antidote` |
| **Fireproof Vest** | `$1,500` | Until death | Alive | 1/round | Reduce fire skill damage by 30% until death. | `fireproof_vest` |
| **Rubber Gloves** | `$1,500` | Until death | Alive | 1/round | Reduce lightning skill damage by 30% until death. | `rubber_gloves` |

## Economy

| Item | Cost | Duration | Buy mode | Limit | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Bounty Contract** | `$600` | Until death | Alive | Max 1 | Earn double the weapon reward for enemy kills until death. | `bounty_contract` |
| **Pickpocket** | `$500` | Until death | Alive | Max 1 | Steal up to $100 per weapon hit every 2s. Each victim can lose $300 per round. | `pickpocket` |

Pickpocket shares the $300 loss limit across all attackers for each victim per round. Bounty Contract uses the weapon reward and respects the server cash limit.

[Default shop configuration](https://github.com/dAn0id/wcs2/blob/v3.6.2/src/WCS2/configs/items.json)
