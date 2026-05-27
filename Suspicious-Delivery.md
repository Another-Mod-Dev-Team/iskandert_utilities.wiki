# Suspicious Delivery

**Suspicious Delivery** (`iska_utils:suspicious_delivery`) is a consumable item that grants a random reward when used. Pack developers configure the loot table via datapack; obtaining (Wandering Trader drop and trade) is handled by the mod.

## Obtaining (vanilla integration)

| Source | Behavior |
|--------|----------|
| **Wandering Trader — trade** | Listed in the `wandering_trader/uncommon` trade pool (`data/iska_utils/villager_trade/wandering_trader/suspicious_delivery_12.json` … `_16.json`). Cost: **12 emeralds** (datapack), up to **8** uses per offer. |
| **Wandering Trader — fallback trade** | If a trader spawns without a Suspicious Delivery offer from datapacks, the mod **injects** one offer (12–16 emeralds, 8 uses). At most **one** Suspicious Delivery trade per trader (duplicates are removed). |
| **Wandering Trader — drop** | **50%** chance to drop one Suspicious Delivery when the trader is killed. |

Tooltip lines (lang keys):

- `tooltip.iska_utils.suspicious_delivery.obtaining0` — dropped by Wandering Trader
- `tooltip.iska_utils.suspicious_delivery.obtaining1` — traded by Wandering Trader
- `tooltip.iska_utils.suspicious_delivery.artifacts_loaded` — shown only if the **Artifacts** mod is loaded (Mimic / Curio compat hint)

## Using the item

- **Use** (right-click): server picks **one** weighted entry from the loaded definition, runs all actions in that entry’s `do` list, then **consumes** one item from the stack.
- Items are dropped at the player’s position (`drop` action). Messages use the same `message` format as [Command Items](Command-Items#message-action).
- If no definition is loaded or all weights are zero, the item is still consumed but nothing is granted.

## Datapack location

Place JSON under:

```text
data/<namespace>/load/iska_utils_obtaining/
```

Or a flat file under `data/<namespace>/load/` with `"type": "iska_utils:suspicious_delivery"` (routed by type).

**Reload:** `/iska_utils_debug reload` or `/reload`.

**Important:** Only **one** definition file is kept at runtime — the last matching file in datapack load order **replaces** the entire table (entries are **not** merged across files). Use a single file or namespace priority you control.

## JSON format

```json
{
  "type": "iska_utils:suspicious_delivery",
  "overwritable": true,
  "entries": [
    {
      "weight": 1,
      "luck": 0,
      "do": [
        { "drop": "iska_utils:drop_of_chaos" }
      ]
    },
    {
      "weight": 3,
      "luck": 0,
      "do": [
        { "message": {
          "target": "@s",
          "distance": 0,
          "color": "#FFD700",
          "in": "action_bar",
          "text": "message.suspicious_delivery.mining_equitizer"
        }},
        { "drop": "iska_utils:mining_equitizer" }
      ]
    }
  ]
}
```

### Root fields

| Field | Description |
|-------|-------------|
| `type` | Must be `iska_utils:suspicious_delivery` |
| `overwritable` | Optional; same semantics as other load JSON (default generation / overwrite protection) |
| `entries` | Array of loot entries (preferred key) |
| `entrities` | Legacy alias for `entries` (typo kept for backward compatibility) |

### Entry fields

| Field | Description |
|-------|-------------|
| `weight` | Relative weight for random selection. Higher = more common. Entries with `weight ≤ 0` are skipped in the total; if the total is 0, the first entry is used. |
| `luck` | Reserved for future use (currently **not** applied to selection). |
| `do` | Ordered list of actions to run when this entry wins |

### Actions in `do`

| Action | JSON | Description |
|--------|------|-------------|
| **Drop** | `{ "drop": "namespace:item_id" }` | Spawns one item entity at the player position |
| **Message** | `{ "message": { ... } }` | Sends a localized message (see [Command Items — Message action](Command-Items#message-action)) |

You can combine multiple actions in one entry (e.g. message then drop).

## Default loot table (mod jar)

The built-in file `data/iska_utils/load/iska_utils_obtaining/suspicious_delivery.json` includes relics and curios, for example:

- `drop_of_chaos` (weight 1)
- `mining_equitizer`, `necrotic_crystal_heart`, `old_brick`, `chosen_cheese`, `ice_diamond`, `sharpened_bone`, `the_roots`, `totem_of_pain`, `cursed_candle`, `busted_crown`, `ritual_gauntlet`, `the_deception` (weight 3 each)

Override by adding your own file in a datapack with the same `type`; ensure it is the winning file if multiple packs define one.

## Localization

Add keys under `assets/<namespace>/lang/` for any `message` actions, for example:

```json
"message.suspicious_delivery.mining_equitizer": "Mining Equitizer found"
```

## Related

- **Mimic extra loot:** tag `iska_utils:curio_compat/mimic` — see [Home — Configurable Tags](Home#configurable-tags)
- **Command items** (same `message` action): [Command-Items](Command-Items)
