# Tool JSON (Iskandert's Library)

**Requires: Iskandert's Library `1.12.0.0.0+`**

JSON tools are **startup scripts**: each entry creates a Library item `iska_lib:<id>` and binds AOE behavior. **New ids require a full game restart** — `/reload` only refreshes AOE overlays for items already registered.

**Owner:** Iskandert's Library.

## Path

- Any `data/<namespace>/load/…` with matching `type` (also scanned at mod construction from configured bootstrap datapack paths)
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

Creates item `iska_lib:super_pick` (iron-tier digger + AOE). Provide client assets under `assets/iska_lib/` as for any other item (26+: also `items/<id>.json`).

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
| `id` | Tool id path (required). Path-only → `iska_lib:<path>`. Full `iska_lib:<path>` also accepted. **Other mod namespaces are not allowed in JSON** |
| `behavior` | `lumberjack`, `excavator`, `scythe`, or `paxel` |
| `range` | AOE radius; default `1` |
| `durability` | Optional. Omit = vanilla per-block AOE damage. `-1` = unbreakable item + no AOE extra damage. `>= 0` = item durability; AOE extras use flat damage once (`0` = extras free) |
| `harvest_tags` | Optional block tag ids (`#` prefix optional); if omitted, defaults per behavior |

## Behaviors

- **lumberjack** — connected logs above the broken block
- **excavator** — cube (pickaxe/shovel tags by default)
- **paxel** — cube (pickaxe/axe/shovel tags by default)
- **scythe** — horizontal disk (crops/flowers/hoe tags by default)

## Java API

Binds AOE to **any existing item id** (any mod) without creating an item. Survives datapack reload and overrides JSON for the same item id.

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

External JSON is merged at **mod construction** from paths listed in Library config `bootstrap.datapack_paths` (KubeJS, Open Loader, Global Packs, instance datapacks). Zip packs are read without extraction. This is what makes startup registration work for pack-folder JSON.

## Reload

`/reload` refreshes AOE overlays only for tools already registered at startup. **Adding a new `id` in JSON does nothing until restart.**
