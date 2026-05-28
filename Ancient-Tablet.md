# Ancient Tablet

**Requires Iskandert's Utilities `3.4.0.0.0` or newer.**

Datapack-driven crafting using the **Ancient Tablet** item (`iska_utils:ancient_tablet`) as a portable **64-slot** container (**one item per slot**, like a bundle).

## Related

| Topic | Page |
|-------|------|
| Suspicious Delivery loot | [Suspicious-Delivery](Suspicious-Delivery) |
| Factory machine | [Factory](Factory-System) |
| Delivery recycle tag | below |

## Datapack location

```text
data/<namespace>/recipe/<any-subfolder>/<name>.json
```

Required root field:

```json
"type": "iska_utils:ancient_tablet"
```

- **One file, many recipes:** the `entries` array can hold **several** recipe objects in the same JSON file.
- **Many files:** every `recipe/**/*.json` with `"type": "iska_utils:ancient_tablet"` is loaded; all `entries` from every file are **appended** into one runtime list (not last-wins per file).

**Reload:** `/reload` or `/iska_utils_debug reload`.

## Using the tablet (mechanics)

| Action | Result |
|--------|--------|
| **Insert** | Click an item stack onto the tablet (bundle-style). Takes **one** item per click; max **64** occupied slots. |
| **Craft** | **Left-click** (air or block) with the tablet in the **main hand** while it holds ingredients. First matching datapack entry wins. |
| **Empty** | **Right-click** drops all stored items on the ground. |

Only **occupied** slots participate in matching, in **insertion order** (slot `0` = first item inserted, then `1`, …).

## Entry schema

One file, two recipes in `entries` (valid and common):

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "must_ordered": false,
      "destroy_if_wrong": false,
      "require": [ "minecraft:rotten_flesh", "minecraft:rotten_flesh" ],
      "produce": [ "minecraft:bone" ]
    },
    {
      "must_ordered": false,
      "destroy_if_wrong": false,
      "require": [ "minecraft:bone", "minecraft:bone" ],
      "produce": [ "minecraft:diamond" ]
    }
  ]
}
```

On left-click craft, the mod tries each entry in order; the **first** full match runs.

### Fields per entry

| Field | Default | Description |
|-------|---------|-------------|
| `must_ordered` | `false` | First N tablet slots (by insertion order) must match `require` **in list order** |
| `destroy_if_wrong` | `false` | Only with `must_ordered`: wrong order **clears the entire tablet** (no output). If `false`, only an action-bar warning is shown |
| `require` | — | Inputs; **tags allowed** (`#namespace:path`) |
| `produce` | — | Outputs; **items only** (no tags) |

### `require` / `produce` syntax

Each array element is either a **string** or an **object**. Every logical slot is **one item** (count `1` in the tablet); `count` on an object **repeats** that requirement across consecutive slots.

| Form | Slots used | Notes |
|------|------------|-------|
| `"minecraft:obsidian"` | 1 | Exact item |
| `"#c:ingots/copper"` | 1 | Any item in tag (`require` only) |
| `{"id": "iska_utils:drop_of_chaos", "count": 8}` | 8 | Same item in 8 consecutive requirements |
| `{"id": "#c:gems/amethyst", "count": 8}` | 8 | Tag in `id` field (see mod default below) |
| `{"item": "minecraft:diamond"}` | 1 | `item` is an alias for `id` |
| `"minecraft:stone_shovel[damage=10]"` | 1 | Item with **damage ≥ 10** (durability used) |

**Produce:** same syntax, but **tags are rejected** (logged at load). Each fulfilled output line gives **one** item stack (size `1`). To grant multiple items, list several outputs or repeat objects with `count`.

### Matching rules

| Mode | Behaviour |
|------|-----------|
| `must_ordered: false` | Each `require` line matches **any unused** occupied slot (order of requirements vs slots does not matter) |
| `must_ordered: true` | Slot `0` must match `require[0]`, slot `1` → `require[1]`, …; if a requirement could match a **later** slot but not the expected index → **wrong order** |
| Recipe scan | Entries are tried in **load order**; the **first** full match is crafted |
| On success | Matched slots are **removed**; each `produce` entry is given to the player (inventory, then drop) |
| Extra items | Items in the tablet that were **not** part of the match stay inside |

---

## Examples

### 1. Default — Chaotic Crystal (mod jar)

`data/iska_utils/recipe/ancient_tablet/chaotic_crystal.json` — unordered, 12 slots total:

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "require": [
        { "id": "#c:gems/amethyst", "count": 8 },
        { "id": "iska_utils:drop_of_chaos", "count": 4 }
      ],
      "produce": [ "iska_utils:chaotic_crystal" ]
    }
  ]
}
```

**In the tablet:** 8× any amethyst gem tag + 4× Drop of Chaos, in **any** slot positions. **Output:** 1× Chaotic Crystal.

---

### 2. Default — Unstable Drop (mod jar)

`data/iska_utils/recipe/ancient_tablet/unstable_drop.json` — unordered, 29 slots:

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "require": [
        { "id": "#c:ingots/copper", "count": 16 },
        { "id": "iska_utils:drop_of_chaos", "count": 8 },
        { "id": "#c:nether_stars", "count": 4 },
        "minecraft:dragon_breath"
      ],
      "produce": [ "iska_utils:unstable_drop" ]
    }
  ]
}
```

**In the tablet:** 16× copper ingot tag, 8× Drop of Chaos, 4× nether star tag, 1× Dragon's Breath. **Output:** 1× Unstable Drop.

---

### 3. Minimal custom recipe

`data/mypack/recipe/ancient_tablet/compact_coal.json`:

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "require": [
        "minecraft:coal",
        "minecraft:coal",
        "minecraft:coal",
        "minecraft:coal"
      ],
      "produce": [ "minecraft:diamond" ]
    }
  ]
}
```

Equivalent to four separate coal slots using the object form:

```json
"require": [ { "id": "minecraft:coal", "count": 4 } ]
```

---

### 4. Ordered ritual (`must_ordered` + `destroy_if_wrong`)

Ingredients must be inserted **in this exact sequence** (first inserted = slot 0):

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "must_ordered": true,
      "destroy_if_wrong": true,
      "require": [
        "minecraft:crying_obsidian",
        "minecraft:ender_pearl",
        "minecraft:blaze_powder",
        "iska_utils:drop_of_chaos"
      ],
      "produce": [ "iska_utils:chaotic_crystal" ]
    }
  ]
}
```

| Tablet order (slots 0→3) | Result |
|--------------------------|--------|
| Crying obsidian → Ender pearl → Blaze powder → Drop of Chaos | Craft succeeds |
| Same items but e.g. ender pearl inserted before crying obsidian | **Entire tablet cleared**, no output |
| Missing one ingredient | No craft |

---

### 5. Ordered without destruction

Same as above but only warns on wrong order (contents kept):

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "must_ordered": true,
      "destroy_if_wrong": false,
      "require": [
        "minecraft:gold_ingot",
        "minecraft:gold_ingot",
        "minecraft:emerald"
      ],
      "produce": [ "minecraft:netherite_ingot" ]
    }
  ]
}
```

Wrong order → action bar: `Wrong component order in the tablet.` (translation key `message.iska_utils.ancient_tablet.wrong_order`).

---

### 6. Damaged tool as ingredient

Requires a stone shovel with **at least 10 damage** (well-used tool):

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "require": [
        "minecraft:stone_shovel[damage=10]",
        "minecraft:flint"
      ],
      "produce": [ "minecraft:iron_ingot" ]
    }
  ]
}
```

---

### 7. Multiple outputs

Each `produce` line is granted separately (here: three diamonds):

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "require": [
        { "id": "minecraft:emerald", "count": 3 }
      ],
      "produce": [
        "minecraft:diamond",
        "minecraft:diamond",
        "minecraft:diamond"
      ]
    }
  ]
}
```

Or compact:

```json
"produce": [ { "id": "minecraft:diamond", "count": 3 } ]
```

(both yield three single-count diamond stacks on success).

---

### 8. Pack override in your namespace

Add `data/mypack/recipe/ancient_tablet/extra.json` with the same `type` (one or more objects in `entries`, or several JSON files). Your recipes are **appended** to the mod defaults unless you remove those recipes in your pack. Load order among namespaces: non-`iska_utils` datapacks typically come after `iska_utils`, so your entries are tried after the mod’s unless you control pack order.

---

## Default mod recipes (summary)

| File | Slots | Output |
|------|-------|--------|
| `recipe/ancient_tablet/chaotic_crystal.json` | 12 | `chaotic_crystal` |
| `recipe/ancient_tablet/unstable_drop.json` | 29 | `unstable_drop` |

Full JSON: see **Examples 1–2** above.

## Delivery recycle → Drop of Chaos

Tag: `iska_utils:delivery_recycle` (`data/iska_utils/tags/item/delivery_recycle.json`)

| Channel | Location |
|---------|----------|
| Factory | `recipe/factory/factory_sources.json` — `"input": "#iska_utils:delivery_recycle"` |
| Crafting table | `recipe/mixed/shapeless/delivery_recycle_to_chaos.json` |

**Note:** Vanilla crafting JSON tag syntax differs between **1.21.1** (`{ "tag": "iska_utils:delivery_recycle" }`) and **1.26** (`"#iska_utils:delivery_recycle"` string). Use the correct file per game version.

## JEI

Category `jei.iska_utils.ancient_tablet`: up to **18** grouped input slots and **18** output slots. Consecutive identical requirements are collapsed with a count badge. Entries with `must_ordered` / `destroy_if_wrong` are flagged in the category (1.21.1 draw text; 1.26 may show slots only).
