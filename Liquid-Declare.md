# Liquid JSON (Iskandert's Library)

**Requires: Iskandert's Library `1.12.0.0.0+`**

Define or overlay liquid behavior via datapack JSON.

**Path:** `data/<namespace>/iska_lib/liquids/<id>.json`

Fluid id becomes `<namespace>:<id>` (`id` defaults to the file name without `.json`).

## Type

Root field: `"type": "iska_lib:liquid"`

Legacy packs that omit `type`, or use a `type` **object** as fluid type properties, still load for compatibility. Prefer the string type plus `type_properties`.

## Example

```json
{
  "type": "iska_lib:liquid",
  "id": "example_gel",
  "tint": "#3A8CFF",
  "light": 0,
  "bucket": true,
  "infinity": false,
  "loggable": true,
  "still": "minecraft:block/water_still",
  "flow": "minecraft:block/water_flow",
  "type_properties": {
    "can_convert_to_source": false,
    "supports_boating": true,
    "can_hydrate": true,
    "can_swim": true,
    "can_drown": true,
    "can_extinguish": true,
    "temperature": 300,
    "viscosity": 1000,
    "density": 1000
  },
  "flow_properties": {
    "tick_rate": 5,
    "slope_find_distance": 4,
    "level_decrease_per_block": 1,
    "explosion_resistance": 100
  },
  "dimension_ticks": [
    {
      "dimension": "minecraft:the_nether",
      "interval": 20,
      "effect": "evaporate"
    }
  ]
}
```

## Fields

| Field | Notes |
|-------|--------|
| `type` | `iska_lib:liquid` |
| `id` | Fluid / block id path (default: file name). Alias: `name` (legacy) |
| `tint` | `#RRGGBB` / `#AARRGGBB` or int |
| `description_id` | Lang key (optional) |
| `light` | 0–15 |
| `bucket` | Register bucket (default `true`) |
| `infinity` / `can_convert_to_source` | Infinite source behavior |
| `loggable` | Water-like hydrate / boat / extinguish (not vanilla `WATERLOGGED`) — **1.12.0.0.0+** |
| `still` / `flow` / `overlay` | Texture ids (`still_texture` / `flowing_texture` / `overlay_texture` aliases) |
| `type_properties` | Subset of fluid type flags (see example). Legacy: root `type` as object |
| `flow_properties` / `flow_props` | Flow tick / slope / level / blast resistance |
| `dimension_ticks` | Periodic transforms per dimension |

### `dimension_ticks[]`

| Field | Notes |
|-------|--------|
| `dimension` | Dimension id (required) |
| `interval` / `interval_ticks` | Ticks between runs (default 20) |
| `transform_to` | Optional fluid/block id to convert into |
| `effect` / `effect_preset` | `evaporate`, `remove`, `convert_to`, `damage` |

## Reload vs register

- **`/reload`:** updates overlays for already-registered fluids: `infinity`, `loggable`, `dimension_ticks`.
- **New fluid ids** from JSON under the Library jar namespace require a **restart** (registry-time registration). Datapacks alone cannot create brand-new fluid blocks after registries freeze.
- Block collision / replaceable defaults are Java registration concerns; JSON does not expose a custom block factory.

## Notes

- JSON path folder is `iska_lib/liquids`; **fluid id namespace** is the datapack namespace (hosting mod / pack).
- `loggable: true` applies water-like type defaults unless overridden in `type_properties`.
- Gases use a separate path and type — see [Gas-Declare](Gas-Declare).

## Java API

**Library `1.12.0.0.0+`**. `LiquidSpec` / registers use the **hosting mod** id (not `iska_lib`).

```java
CONDENSED = IskaLibLiquids.registerLiquid(
        modEventBus,
        new LiquidRegistrationRegisters(FLUID_TYPES, FLUIDS, BLOCKS, ITEMS),
        LiquidSpec.withThinVanillaWaterSprites(
                YourMod.MOD_ID,           // host modid
                "condensed_knowledge",
                0xFF55FF88,
                "fluid.your_mod.condensed_knowledge",
                10,
                true));
```

Only Library-owned jar fluids use `registerLibraryLiquid` / `iska_lib` registers.
