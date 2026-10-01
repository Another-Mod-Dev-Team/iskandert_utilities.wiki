# Tool JSON (Iskandert's Library)

**Requires: Iskandert's Library `1.12.0.0.0+`** (Utilities `3.13.0.0.0+` if you ship Utils datapacks that reference tools).

Bind AOE break behaviors to **existing items** (no new items required).

**Owner:** Iskandert's Library. **Item id** may use any mod namespace.

## Path

- Any `data/<namespace>/load/…` with matching `type` (namespace and subfolder free) — **1.12.0.0.0+**
- Recommended: `load/iska_lib_tools/` or `load/iska_utils_tools/`
- Sidecar (one tool per file, `type` optional): `iska_lib/tools/` or `iska_utils/tools/`

## Type

Canonical: `iska_lib:tools` (**1.12.0.0.0+**)  
Alias: `iska_utils:tools`

## Batch example

```json
{
  "type": "iska_lib:tools",
  "tools": [
    {
      "item": "iska_utils:entropic_paxel",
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
  "item": "my_mod:super_pick",
  "behavior": "excavator",
  "range": 1
}
```

## Fields

| Field | Description |
|-------|-------------|
| `item` | Item id to attach behavior to (required) |
| `behavior` | `lumberjack`, `excavator`, `scythe`, or `paxel` (aliases: `tree`/`log`, `hammer`/`drill`, `harvest`) |
| `range` | AOE radius; default `1` |
| `harvest_tags` | Optional block tag ids (`#` prefix optional); if omitted, defaults per behavior |

## Behaviors

- **lumberjack** — connected logs above the broken block
- **excavator** — cube (pickaxe/shovel tags by default)
- **paxel** — cube (pickaxe/axe/shovel tags by default)
- **scythe** — horizontal disk (crops/flowers/hoe tags by default)

## Java API

**Library `1.12.0.0.0+`**

```java
ToolBehaviorLoader.register(itemId, ToolBehaviorType.PAXEL, 1);
ToolBehaviorLoader.register(itemId, ToolBehaviorType.EXCAVATOR, 1, List.of(BlockTags.MINEABLE_WITH_PICKAXE));
```

Java registrations survive datapack reload and override JSON for the same item id.

## Reload

`/reload`, Library reload listeners, or Utils `/iska_lib_dev reload` (re-invokes Library loader).
