# Ancient Tablet (packdev)

Datapack-driven crafting using the **Ancient Tablet** item (`iska_utils:ancient_tablet`) as a portable 64-slot container (one item per slot).

Player usage: see in-game [GuideME](GuideME) — not duplicated here.

## Related

| Topic | Page |
|-------|------|
| Suspicious Delivery loot | [Suspicious-Delivery](Suspicious-Delivery) |
| Unstable Drop decay config | [Unstable-Drop](Unstable-Drop) |
| Factory machine | [Home](Home) (Factory sources under `recipe/factory/`) |
| Delivery recycle tag | below |

## Datapack location

```text
data/<namespace>/recipe/<any-subfolder>/<name>.json
```

Required root field:

```json
"type": "iska_utils:ancient_tablet"
```

All `entries` from all matching files are **merged** (not last-wins).

**Reload:** `/reload` or `/iska_utils_debug reload`.

## Entry schema

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "must_ordered": false,
      "destroy_if_wrong": false,
      "require": [ "..." ],
      "produce": [ "..." ]
    }
  ]
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `must_ordered` | `false` | First N tablet slots must match `require` in order |
| `destroy_if_wrong` | `false` | With `must_ordered`: failed order match clears tablet (no output) |
| `require` | — | Inputs; **tags allowed** (`#namespace:path`) |
| `produce` | — | Outputs; **items only** |

### `require` / `produce` forms

| Form | Meaning |
|------|---------|
| `"minecraft:obsidian"` | 1 slot |
| `"#c:ingots/copper"` | 1 slot (require only) |
| `{"id":"iska_utils:drop_of_chaos","count":8}` | 8 consecutive slots |
| `"minecraft:stone_shovel[damage=10]"` | Item with `damage` ≥ 10 |

## Default mod recipes

| File | Output |
|------|--------|
| `recipe/ancient_tablet/unstable_drop.json` | `unstable_drop` |
| `recipe/ancient_tablet/chaotic_crystal.json` | `chaotic_crystal` |

## Delivery recycle → Drop of Chaos

Tag: `iska_utils:delivery_recycle` (`data/iska_utils/tags/item/delivery_recycle.json`)

| Channel | Location |
|---------|----------|
| Factory | `recipe/factory/factory_sources.json` — `"input": "#iska_utils:delivery_recycle"` |
| Crafting table | `recipe/mixed/shapeless/delivery_recycle_to_chaos.json` |

**Note:** Vanilla crafting JSON tag syntax differs between **1.21.1** (`{ "tag": "iska_utils:delivery_recycle" }`) and **1.26** (`"#iska_utils:delivery_recycle"` string). Use the correct file per game version.

## JEI

Category `jei.iska_utils.ancient_tablet`: up to **18** grouped input slots and **18** output slots. Consecutive identical requirements are collapsed with a count badge. Entries with `must_ordered` / `destroy_if_wrong` are flagged in the category (1.21.1 draw text; 1.26 may show slots only).
