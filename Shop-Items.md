# Shop Items

**WCS2** ships with **18 shop items** (`v3.0.2`), purchased with in-game CS2 cash (`$`).

All 18 default prices now fit within a $10,000 cash limit. Tome of Experience costs $3,000, Scroll of Respawn $8,000 and Rune of Wisdom $9,000. Effects and purchase limits are unchanged.

**Existing servers keep their active shop configuration.** To preserve customizations, merge the new costs from `defaults/configs/items.json` into `configs/items.json` and run `wcs_reload`. To replace the entire shop, back up your file first and run `wcs_sync_defaults items.json` after updating.

During warmup you can browse the shop. Purchases, gifts, rebuys and automatic purchases resume after warmup. Existing servers keep their customized item list. Review `wcs_sync_defaults list` before applying changes.

- Open the shop menu with **`!shop`** (or **`!shopmenu`**) — currently buyable items are automatically sorted to the top, while owned, limit-capped, or unaffordable items move to the bottom.
- Quick-buy directly from chat with **`!shop <item>`** (e.g. `!shop boots`, `!shop tome`, `!shop plate`).
- Re-purchase your previous non-instant items with **`!rebuy`** or enable **Auto-Buy on Spawn** inside `!shop` / `!settings`.
- Inspect all item descriptions with **`!shopinfo`** or inspect a single item's full details with **`!shopinfo <item>`**.
- Gift an item to a teammate with **`!gift`** (2-stage menu) or **`!gift <teammate> <item>`** when `shop_gift_enabled` is enabled in `configs/wcs.json` (max 1 gift per payer per round).

> **Duration rules:**
> - **Until Death** items persist across rounds as long as you stay alive and are eligible for `!rebuy` / Auto-Buy.
> - **Instant** items trigger immediately on purchase and are excluded from `!rebuy` / Auto-Buy.

---

## Defense & Survivability

| Item | Cost | Duration | Buy Mode | Limits | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Belt of Vitality** | `$1,800` | Until Death | Alive Only | Max 1 | Regenerates `+2 HP/s` back to max health. | `belt_of_vitality` |
| **Gem of Life** | `$2,800` | Until Death | Alive Only | Max 1 | Grants `+50` bonus max health until death. | `gem_of_life` |
| **Stoneform Plate** | `$1,900` | Until Death | Alive Only | Max 1 | Grants `+75` bonus armor (cap `175`) + Helmet at the cost of `-10%` movement speed. | `stoneform_plate` |
| **Talisman of Evasion** | `$3,800` | Until Death | Alive Only | Max 1 | `20%` chance to evade incoming attacks. | `talisman_of_evasion` |
| **Mirror Shield** | `$1,600` | Until Death | Alive Only | Max 1 | `25%` chance when hit to reflect `6–12` damage back to the attacker. | `mirror_shield` |
| **Helm of Excellence** | `$3,600` | Until Death | Alive Only | Max 1 | Blocks the first headshot taken (`1x`). | `helm_of_excellence` |
| **Scroll of Respawn** | `$8,000` | Until Death | Alive Only | Max 1 · 1/round | Automatically respawns you once `2s` after death in the same round. | `scroll_of_respawn` |

## Mobility & Stealth

| Item | Cost | Duration | Buy Mode | Limits | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Sock of Feathers** | `$1,400` | Until Death | Alive Only | Max 1 | Decreases gravity by `-50%` for higher jumps. | `sock_of_feathers` |
| **Softlanding Boots** | `$800` | Until Death | Alive Only | Max 1 | Complete **Fall Damage Immunity** until death. | `softlanding_boots` |
| **Boots of Speed** | `$2,700` | Until Death | Alive Only | Max 1 | Increases movement speed by `+25%` until death. | `boots_of_speed` |
| **Amulet of the Cat** | `$3,500` | Until Death | Alive Only | Max 1 | Grants **Silent Footsteps** until death. | `amulet_of_the_cat` |
| **Cloak of Shadows** | `$4,800` | Until Death | Alive Only | Max 1 | Grants `40%` **Invisibility** until death. | `cloak_of_shadows` |

## Combat & Utility

| Item | Cost | Duration | Buy Mode | Limits | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Extended Magazine** | `$2,000` | Until Death | Alive Only | Max 1 · 1/round | `+50%` magazine size on primary & secondary weapons. Full magazines receive the bonus on purchase and after completed manual or empty reloads, including the final spare. CS2 manages spare magazines. | `extended_magazine` |
| **Vampire Dagger** | `$2,200` | Until Death | Alive Only | Max 1 | `50%` chance on weapon hit to heal `15%` of damage dealt (up to `150` dmg per hit, capped at max HP). | `vampire_dagger` |
| **Orb of Frost** | `$2,600` | Until Death | Alive Only | Max 1 | `35%` chance on hit to slow the enemy by `30%` for `2s`. | `orb_of_frost` |

## Instant & Consumables

| Item | Cost | Duration | Buy Mode | Limits | Effect | Key |
| --- | ---: | --- | --- | --- | --- | --- |
| **Tome of Experience** | `$3,000` | Instant | Alive or Dead | 1/round | Instantly grants `+120 XP` to your active race. | `tome_of_experience` |
| **Steady Grip** | `$3,200` | Instant | Alive Only | 1/round | Eliminates weapon recoil (`no_recoil`) for `18s` (clears on expiry, death, or round end). | `steady_grip` |
| **Rune of Wisdom** | `$9,000` | Instant | Alive or Dead | Unlimited | Instantly grants `+1 level` (`33%` chance for `+2 levels`) to your active race. | `rune_of_wisdom` |

---

*All values match the bundled `configs/items.json` (`WCS2 v3.0.2`). Server admins can customize prices, limits, and effects in `plugins/WCS2/configs/items.json` and apply changes live with `wcs_reload`.*
