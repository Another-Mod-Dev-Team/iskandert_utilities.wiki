# Gas JSON (Iskandert's Library)

**Requires: Iskandert's Library `1.12.0.0.0+`**

Define gases via datapack JSON (same ownership model as liquids).

**Path:** `data/<namespace>/iska_lib/gases/<id>.json`

Registered fluid source id becomes `<namespace>:gas_fluid_<id>`; block id `<namespace>:gas_<id>`; bucket `<namespace>:gas_<id>_bucket`.

## Type

Root field: `"type": "iska_lib:gas"`

Legacy packs that omit `type`, or use a `type` **object** as fluid type properties, still load for compatibility. Prefer the string type plus `type_properties`.

## Example

```json
{
  "type": "iska_lib:gas",
  "id": "example_vapor",
  "tint": "#A0E0FF",
  "light": 0,
  "tick_interval": 10,
  "type_properties": {
    "can_swim": false,
    "can_drown": false,
    "can_extinguish": false,
    "can_convert_to_source": false,
    "supports_boating": false,
    "can_hydrate": false,
    "density": -1000,
    "temperature": 300,
    "viscosity": 200
  },
  "flow_properties": {
    "tick_rate": 5,
    "slope_find_distance": 4,
    "level_decrease_per_block": 1,
    "explosion_resistance": 100
  }
}
```

## Fields

| Field | Notes |
|-------|--------|
| `type` | `iska_lib:gas` |
| `id` | Gas name path (default: file name). Alias: `name` (legacy) |
| `tint` | `#RRGGBB` / `#AARRGGBB` or int |
| `description_id` | Lang key (optional; default `fluid.<ns>.gas_fluid_<id>`) |
| `light` | 0–15 |
| `tick_interval` / `tickInterval` | Gas block tick interval (default 10) |
| `type_properties` | Subset of fluid type flags (see example). Legacy: root `type` as object; alias `fluid_type` |
| `flow_properties` / `flow_props` | Flow tick / slope / level / blast resistance |

## Reload vs register

- Jar JSON under `data/iska_lib/iska_lib/gases/` is registered at Library init via `registerLibraryGas`.
- **`/reload`:** re-parses and validates definitions; **new gas ids still require a restart** for registry-time registration.
- Consumer mods can also register in Java with `IskaLibGases.registerGas` using the **hosting mod** id.

## Notes

- JSON path folder is `iska_lib/gases`; **namespace** is the datapack namespace (hosting mod / pack).
- Liquids use [Liquid-Declare](Liquid-Declare) (`iska_lib:liquid` / `iska_lib/liquids`).

## Java API

```java
EXAMPLE = IskaLibGases.registerGas(
        modEventBus,
        new GasRegistrationRegisters(FLUID_TYPES, FLUIDS, BLOCKS, ITEMS),
        new GasSpec(YourMod.MOD_ID, "example_vapor", 0xFFA0E0FF));
```

Only Library-owned jar gases use `registerLibraryGas` / `iska_lib` registers.
