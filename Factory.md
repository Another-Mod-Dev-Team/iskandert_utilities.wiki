# Factory

**Requires Iskandert's Utilities `3.3.0.0.0` or newer.**

Datapack-driven processing machine (`iska_utils:factory`): one input stack, player-selected output variant, optional RF/FE per operation.

## Related

| Topic | Page |
|-------|------|
| Delivery recycle → Drop of Chaos | [Ancient-Tablet](Ancient-Tablet#delivery-recycle--drop-of-chaos) |

## Datapack location

```text
data/<namespace>/recipe/<any-subfolder>/<name>.json
```

Required root field (canonical):

```json
"type": "iska_utils:factory"
```

The mod scans **all** `recipe/**/*.json` in each namespace and keeps only files whose `"type"` is `iska_utils:factory` (or legacy `iska_utils:factory_sources`). Other recipe types (e.g. `minecraft:crafting_shaped` for the block item) are ignored by the Factory loader.

- **One file, many mappings:** the `recipes` array can hold several rows in the same JSON file.
- **Many files:** all matching files are **merged** into one runtime list (order: `iska_utils` namespace first, then others; first match wins in-game).

Mod convention: `data/iska_utils/recipe/factory/` (mappings + shaped crafting for the block).

**Reload:** `/reload` or `/iska_utils_debug reload`.

## Recipe schema (`iska_utils:factory`)

```json
{
  "type": "iska_utils:factory",
  "recipes": [
    {
      "input": "iska_utils:dye_berry",
      "amount": 3,
      "energy_per_operation": 1,
      "select": [
        { "output": "minecraft:white_dye", "amount": 4 },
        { "output": "minecraft:orange_dye", "amount": 4 }
      ]
    },
    {
      "input": "#iska_utils:delivery_recycle",
      "amount": 1,
      "select": [
        { "output": "iska_utils:drop_of_chaos", "amount": 1 }
      ]
    }
  ]
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `input` | — | Item id (`namespace:path`) or tag (`#namespace:path`) |
| `amount` | `1` | Input items consumed **per operation** |
| `select` | — | Output variants; player picks one in the GUI |
| `energy_per_operation` | `1` | RF/FE cost per operation (ignored if the machine energy buffer is disabled in mod server config) |

Each `select` entry:

| Field | Default | Description |
|-------|---------|-------------|
| `output` | — | Output item id |
| `amount` | `1` | Output count per operation |

Output ids that are not registered (e.g. optional mod compat) are **skipped** at load time; the row is kept if at least one output remains.

## Legacy schema (`iska_utils:factory_sources`)

Older packs may use `"type": "iska_utils:factory_sources"` with a `sources` array and `colors` entries using `"id"` instead of `"output"`. Prefer `iska_utils:factory` + `recipes` + `select` for new datapacks.

## Machine behaviour

- **Slots:** input + output (auto-crafts while input matches a mapping, output has space, and redstone allows).
- **Output choice:** scroll/select in GUI; last choice per input mapping is remembered.
- **Redstone modes (GUI):** none / low / high / pulse (one op per rising edge) / disabled.
- **Energy:** optional RF/FE buffer; when buffer size is `0` in server config, energy is not used.

Default mappings: `data/iska_utils/recipe/factory/factory_sources.json` (dye berry → dyes, delivery recycle tag → drop of chaos).

Block crafting (shaped): `data/iska_utils/recipe/factory/factory.json` — normal `minecraft:crafting_shaped`, not `iska_utils:factory`.

## JEI

Category `jei.iska_utils.factory`: representative input stack(s) and a **9×3** output grid (up to **27** outputs per page; extra pages when a mapping has more variants). Tag inputs expand to all tag members in JEI.

## First match

If two mappings accept the same input item, the **first loaded** mapping wins (`findSource` scan order).
