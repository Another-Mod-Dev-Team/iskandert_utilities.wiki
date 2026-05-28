# Factory

**Requires Iskandert's Utilities `3.3.0.0.0` or newer.**

Datapack-driven processing machine (`iska_utils:factory`): one input stack, player-selected output variant, optional RF/FE per operation.

## Related

| Topic | Page |
|-------|------|
| Delivery recycle → Drop of Chaos | [Ancient-Tablet](Ancient-Tablet#delivery-recycle--drop-of-chaos) |
| Suspicious Delivery (similar JEI layout) | [Suspicious-Delivery](Suspicious-Delivery) |

## Datapack location

```text
data/<namespace>/recipe/factory/<name>.json
```

Required root field (canonical):

```json
"type": "iska_utils:factory"
```

Every file under `recipe/factory/` is loaded; all `recipes` rows from all files are **merged** into one runtime list (add your own JSON files; do not rely on overwriting a single file unless you replace the whole recipe holder).

**Reload:** `/reload` or `/iska_utils_debug reload` (factory mappings only; block crafting uses normal recipes).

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
