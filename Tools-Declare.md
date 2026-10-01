# Tool JSON (Iskandert's Library)

**Requires: Iskandert's Library `1.12.0.0.0+`**

Bind AOE break behaviors to **existing items** (no new items required).

**Owner:** Iskandert's Library. **Item id** may use any mod namespace.

## Path

- Any `data/<namespace>/load/…` with matching `type` (namespace and subfolder free) — **1.12.0.0.0+**
- Recommended: `load/iska_lib_tools/`
- Sidecar (one tool per file): `iska_lib/tools/`

## Type

Root field (required): `"type": "iska_lib:tools"`

## Batch example

```json
{
  "type": "iska_lib:tools",
  "tools": [
    {
      "item": "my_mod:super_pick",
      "behavior": "paxel",
      "range": 1,
      "harvest_tags": ["minecraft:mineable/pickaxe"]
    }
  ]
}
```

## Single-tool example

```json
{
  "type": "iska_lib:tools",
  "item": "my_mod:super_pick",
  "behavior": "excavator",
  "range": 1
}
```

## Fields

| Field | Description |
|-------|-------------|
| `type` | `iska_lib:tools` (required) |
| `item` | Item id to attach behavior to (required) |
| `behavior` | `lumberjack`, `excavator`, `scythe`, or `paxel` |
| `range` | AOE radius; default `1` |
| `harvest_tags` | Optional block tag ids (`#` prefix optional); if omitted, defaults per behavior |

## Behaviors

- **lumberjack** — connected logs above the broken block
- **excavator** — cube (pickaxe/shovel tags by default)
- **paxel** — cube (pickaxe/axe/shovel tags by default)
- **scythe** — horizontal disk (crops/flowers/hoe tags by default)

## Java API

**Library `1.12.0.0.0+`**. Item id namespace = **hosting mod** (not `iska_lib`).

```java
// e.g. YourMod.MOD_ID + ":my_paxel"
ToolBehaviorLoader.register(
        ResourceLocation.fromNamespaceAndPath(YourMod.MOD_ID, "my_paxel"),
        ToolBehaviorType.PAXEL,
        1);
ToolBehaviorLoader.register(
        ResourceLocation.fromNamespaceAndPath(YourMod.MOD_ID, "my_hammer"),
        ToolBehaviorType.EXCAVATOR,
        1,
        List.of(BlockTags.MINEABLE_WITH_PICKAXE));
```

Java registrations survive datapack reload and override JSON for the same item id.

## Reload

`/reload` or Library server reload listeners.
