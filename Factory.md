# Factory

**Requires Iskandert's Utilities `3.3.0.0.0` or newer.**

Datapack-driven processing machine (`iska_utils:factory`): one input stack, player-selected output variant, optional RF/FE per operation. Can also act as an **alternative Stonecutter** for vanilla `minecraft:stonecutting` recipes (runtime lookup; not datapack rows).

## Related

| Topic | Page |
|-------|------|
| Delivery recycle → Drop of Entropy | [Ancient-Tablet-and-Table](Ancient-Tablet-and-Table#delivery-recycle--drop-of-entropy) |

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
        { "output": "iska_utils:drop_of_entropy", "amount": 1 }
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

### Stonecutter compatibility

When enabled in server config (see **dev** below), the Factory accepts any input that has a **vanilla stonecutter** recipe (`minecraft:stonecutting`), if no `iska_utils:factory` mapping matches first.

- **Priority:** datapack `iska_utils:factory` mappings are checked first; stonecutter is a **fallback** only.
- **GUI:** same output grid as custom mappings — all stonecutter results for that input appear as selectable variants (1 input item per operation).
- **Energy:** stonecutter-style operations use **`005_factory_stonecutter_energy_per_operation`** (default **5** RF/op) when the Factory energy buffer is enabled (`303_factoryEnergyBuffer` > 0). Datapack rows still use each recipe’s `energy_per_operation`.
- **JEI:** stonecutter recipes are **not** listed in the mod Factory JEI category (`jei.iska_utils.factory`). They stay in vanilla **Stonecutter** JEI. When `004_factory_stonecutter_enabled` is `true`, the **Factory block** is also registered as a **crafting station** for that Stonecutter category (alongside `minecraft:stonecutter`), so players can see the Factory as an alternative workstation there.

### Server config (`dev`)

| Key | Default | Description |
|-----|---------|-------------|
| `004_factory_stonecutter_enabled` | `true` | Allow stonecutter fallback when no datapack mapping matches |
| `005_factory_stonecutter_energy_per_operation` | `5` | RF/FE per stonecutter-style operation (ignored if `303_factoryEnergyBuffer` = 0) |

When `004_factory_stonecutter_enabled` is `false`, the Factory only accepts inputs defined by `iska_utils:factory` datapacks.

Default mappings: `data/iska_utils/recipe/factory/factory_sources.json` (dye berry → dyes, delivery recycle tag → drop of entropy).

Block crafting (shaped): `data/iska_utils/recipe/factory/factory.json` — normal `minecraft:crafting_shaped`, not `iska_utils:factory`.

## JEI

Category `jei.iska_utils.factory`: representative input stack(s) and a **9×3** output grid (up to **27** outputs per page; extra pages when a mapping has more variants). Tag inputs expand to all tag members in JEI. **Only datapack `iska_utils:factory` mappings** — not stonecutter fallback recipes.

**Stonecutter category (vanilla JEI):** shows every `minecraft:stonecutting` recipe. With stonecutter mode enabled, the Factory item appears as an additional crafting station for that category (see **Stonecutter compatibility** above). Datapack Factory mappings never duplicate into the Stonecutter list.

## First match

If two mappings accept the same input item, the **first loaded** mapping wins (`findSource` scan order).
