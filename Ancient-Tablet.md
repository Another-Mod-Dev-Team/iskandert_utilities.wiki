# Ancient Tablet

**Requires Iskandert's Utilities `3.4.0.0.0` or newer.**

Datapack-driven crafting using the **Ancient Tablet** item (`iska_utils:ancient_tablet`) as a portable **64-slot** container (**one item per slot**, like a bundle).

## Related

| Topic | Page |
|-------|------|
| Suspicious Delivery loot | [Suspicious-Delivery](Suspicious-Delivery) |
| Factory machine | [Factory](Factory) |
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
| `destroy_if_wrong` | `false` | Only with `must_ordered`. Wrong slot order: see **Wrong order** below (ignored if `must_ordered` is `false`) |
| `require` | — | Inputs; **tags allowed** (`#namespace:path`) |
| `produce` | — | Outputs; **items only** (no tags) |

### `require` / `produce` syntax

Each array element is either a **string** or an **object**. Every logical slot is **one item** (count `1` in the tablet); `count` on an object **repeats** that requirement across consecutive slots.

| Form | Slots used | Notes |
|------|------------|-------|
| `"minecraft:obsidian"` | 1 | Exact item |
| `"#c:ingots/copper"` | 1 | Any item in tag (`require` only) |
| `{"id": "iska_utils:drop_of_entropy", "count": 8}` | 8 | Same item in 8 consecutive requirements |
| `{"id": "#c:gems/amethyst", "count": 8}` | 8 | Tag in `id` field (see mod default below) |
| `{"item": "minecraft:diamond"}` | 1 | `item` is an alias for `id` |
| `"minecraft:stone_shovel[damage=10]"` | 1 | Item with **damage ≥ 10** (durability used) |

**Produce:** same syntax, but **tags are rejected** (logged at load). Each fulfilled output line gives **one** item stack (size `1`). To grant multiple items, list several outputs or repeat objects with `count`.

### Matching rules

| Mode | Behaviour |
|------|-----------|
| `must_ordered: false` | Each `require` line matches **any unused** occupied slot. `destroy_if_wrong` has **no effect** |
| `must_ordered: true` | Slot `0` → `require[0]`, slot `1` → `require[1]`, … |
| Wrong order | Only when `must_ordered: true`: a required item is in the tablet but **not** at the expected slot, while it **would** match a later slot → see table below |
| Recipe scan | Entries in **load order**; stops on first `SUCCESS` **or** first `WRONG_ORDER` (later entries are not tried) |
| On success | Matched slots removed; outputs to inventory (then ground drop). Sound: stonecutter take result |
| Extra items | Unmatched items stay in the tablet |

### Wrong order (`must_ordered: true`)

You have the right ingredients but inserted them in the **wrong sequence** (first inserted = slot `0`):

| `destroy_if_wrong` | Feedback | Items |
|--------------------|----------|-------|
| `false` (default) | **Action bar** (no sound): *Wrong component order in the tablet.* / IT: *Ordine dei componenti errato nella tavoletta.* | **Kept** — fix order and left-click again |
| `true` | **Action bar** + sound: fire extinguish — *Wrong component order. The tablet contents were destroyed.* / IT: *Ordine dei componenti errato. Il contenuto della tavoletta è stato distrutto.* (`wrong_order_destroyed`) | **Deleted** — `clear()` wipes tablet NBT; items are **not** dropped on the ground |

`destroy_if_wrong` without `must_ordered` does nothing (wrong order is never detected).

---

## Examples

### 1. Default — Entropy Crystal (mod jar)

First entry in `data/iska_utils/recipe/ancient_tablet/ancient_tablet.json` — unordered, 12 slots total:

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "require": [
        { "id": "#c:gems/amethyst", "count": 8 },
        { "id": "iska_utils:drop_of_entropy", "count": 4 }
      ],
      "produce": [ "iska_utils:entropy_crystal" ]
    }
  ]
}
```

**In the tablet:** 8× any amethyst gem tag + 4× Drop of Entropy, in **any** slot positions. **Output:** 1× Entropy Crystal.

---

### 2. Default — Unstable Entropy Catalyst (mod jar)

Second entry in the same `ancient_tablet.json` — unordered, 29 slots:

```json
{
  "type": "iska_utils:ancient_tablet",
  "entries": [
    {
      "require": [
        { "id": "#c:ingots/copper", "count": 16 },
        { "id": "iska_utils:drop_of_entropy", "count": 8 },
        { "id": "#c:nether_stars", "count": 4 },
        "minecraft:dragon_breath"
      ],
      "produce": [ "iska_utils:unstable_entropy_catalyst" ]
    }
  ]
}
```

**In the tablet:** 16× copper ingot tag, 8× Drop of Entropy, 4× nether star tag, 1× Dragon's Breath. **Output:** 1× Unstable Entropy Catalyst.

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

### 4. Ordered ritual — harsh (`must_ordered` + `destroy_if_wrong: true`)

Ingredients must be inserted **in this exact sequence** (first inserted = slot 0). Wrong order **deletes** all tablet contents (no refund, no drops):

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
        "iska_utils:drop_of_entropy"
      ],
      "produce": [ "iska_utils:entropy_crystal" ]
    }
  ]
}
```

| Tablet order (slots 0→3) | Result |
|--------------------------|--------|
| Crying obsidian → Ender pearl → Blaze powder → Drop of Entropy | Craft succeeds |
| Same items but e.g. ender pearl inserted before crying obsidian | Contents **wiped** + action bar (`wrong_order_destroyed`) + extinguish sound |
| Missing one ingredient | No craft (no punishment) |

---

### 5. Ordered — warning only (`destroy_if_wrong: false`)

Same ordering rules; mistake = action bar only, **items stay**:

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

Wrong order → action bar only (`message.iska_utils.ancient_tablet.wrong_order`). No sound.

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

Single file `recipe/ancient_tablet/ancient_tablet.json` with two `entries`:

| Entry | Slots | Output |
|-------|-------|--------|
| 1 | 12 | `entropy_crystal` |
| 2 | 29 | `unstable_entropy_catalyst` |

Full JSON: see **Examples 1–2** above.

## Delivery recycle → Drop of Entropy

Tag: `iska_utils:delivery_recycle` (`data/iska_utils/tags/item/delivery_recycle.json`)

| Channel | Location |
|---------|----------|
| Factory | any `recipe/**/*.json` with `"type": "iska_utils:factory"` — default: `recipe/factory/factory_sources.json` (`"#iska_utils:delivery_recycle"`) |
| Crafting table | `recipe/mixed/shapeless/delivery_recycle_to_entropy.json` |

**Note:** Vanilla crafting JSON tag syntax differs between **1.21.1** (`{ "tag": "iska_utils:delivery_recycle" }`) and **1.26** (`"#iska_utils:delivery_recycle"` string). Use the correct file per game version.

## JEI

Category `jei.iska_utils.ancient_tablet`: up to **18** grouped input slots and **18** output slots. Consecutive identical requirements are collapsed with a count badge.

**Warning lines** (drawn under the recipe on **1.21.1** only; **1.26** category draws slots/background but not these strings yet):

| Shown when | Key | English | Italiano |
|------------|-----|---------|----------|
| `must_ordered: true` | `jei.iska_utils.ancient_tablet.warn_ordered` | Requires exact slot order (must_ordered). | Richiede ordine esatto negli slot (must_ordered). |
| `must_ordered` **and** `destroy_if_wrong: true` | `jei.iska_utils.ancient_tablet.warn_destroy` | Wrong order destroys contents (destroy_if_wrong). | Ordine errato distrugge il contenuto (destroy_if_wrong). |

`destroy_if_wrong` alone (without `must_ordered`) shows **no** destroy warning in JEI — matching in-game behaviour.
