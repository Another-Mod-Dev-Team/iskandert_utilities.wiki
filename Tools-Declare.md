# Tool JSON (Iskandert's Library)

**Requires: Iskandert's Library `1.12.0.0.0+`**

Bind AOE break behaviors to items. JSON bindings always use the Library namespace.

**Owner:** Iskandert's Library. JSON `id` → always `iska_lib:<id>`. Other mod item ids only via Java API.

## Path

- Any `data/<namespace>/load/…` with matching `type` (namespace and subfolder free)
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
      "id": "super_pick",
      "behavior": "paxel",
      "range": 1,
      "durability": -1,
      "harvest_tags": ["minecraft:mineable/pickaxe"]
    }
  ]
}
```

## Single-tool example

```json
{
  "type": "iska_lib:tools",
  "id": "super_pick",
  "behavior": "excavator",
  "range": 1,
  "durability": 1
}
```

## Fields

| Field | Description |
|-------|-------------|
| `type` | `iska_lib:tools` (required) |
| `id` | Path id (required). Always registered as `iska_lib:<id>` (namespace in value is stripped) |
| `behavior` | `lumberjack`, `excavator`, `scythe`, or `paxel` |
| `range` | AOE radius; default `1` |
| `durability` | Optional. Omit = vanilla per-block AOE damage. `-1` = infinite (no AOE extra damage). `>= 0` = flat damage once for all extra blocks (`0` = extras free) |
| `harvest_tags` | Optional block tag ids (`#` prefix optional); if omitted, defaults per behavior |

## Behaviors

- **lumberjack** — connected logs above the broken block
- **excavator** — cube (pickaxe/shovel tags by default)
- **paxel** — cube (pickaxe/axe/shovel tags by default)
- **scythe** — horizontal disk (crops/flowers/hoe tags by default)

## Java API

Any hosting-mod item id. Survives datapack reload and overrides JSON for the same item id.

```java
ToolBehaviorLoader.register(
        ResourceLocation.fromNamespaceAndPath(YourMod.MOD_ID, "my_paxel"),
        ToolBehaviorType.PAXEL,
        1);
ToolBehaviorLoader.register(
        ResourceLocation.fromNamespaceAndPath(YourMod.MOD_ID, "my_hammer"),
        ToolBehaviorType.EXCAVATOR,
        1,
        List.of(BlockTags.MINEABLE_WITH_PICKAXE),
        ToolBehaviorDefinition.DURABILITY_INFINITE);
```

## Bootstrap paths

External JSON is also merged at mod init from paths listed in Library config `bootstrap.datapack_paths` (KubeJS, Open Loader, Global Packs, instance datapacks). Zip packs are read without extraction.

## Reload

`/reload` or Library server reload listeners.
