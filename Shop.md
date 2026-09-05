# Shop

Shop with team support, multiple currencies, categories and stages.

Starting with version of Iskandert's Utilites 3.1.0.0.1 & Iskandert's Library 1.1.0.0.1, the iska_utils_debug/iska_utils_library hand command provides the exact, working syntax for cases involving NBT/CompoundTag for items.

## Shop Editor (`/iska_utils_shop edit`)

In-game GUI to edit the three shop JSON workspace files on the **server** (permission level 2).

- **Command:** `/iska_utils_shop edit`
- **Lock:** only one editor at a time; if busy, the command fails with the holder’s name (no lock steal)
- **Config:** `011_shop_edit_work_path` (shop section), default `kubejs/data/iska_utils/load/iska_utils_shop` (relative to the game directory)
- **Files (same names as jar defaults):**
  - `default_currencies.json`
  - `default_categories.json`
  - `default_entries.json`
- **Bootstrap:** if missing, categories/entries are copied from Utils jar; currencies from Library jar at the same path `data/iska_utils/load/iska_utils_shop/`. Only if a jar resource is unavailable does the editor fall back to an empty array file.
- **Load:** the editor reads only these three workspace files (not the merged runtime snapshot).
- **Autosave:** every edit writes the corresponding JSON immediately.
- **Apply live shop:** closing the editor shows a final screen reminding you to run **`/reload`**. Autosave writes the workspace files but does not reload the live shop by itself. (`/iska_utils_shop reload` alone is only a partial shop reload and is not the primary apply path.)

The GUI is a single screen with sub-views (categories → entries, currencies, edit forms). Resource pickers cycle `id` / `id[components]` / `#tag` (items, fluids, and gases each use their own id/tag variants); JEI ghost slots work on category icons and entry resources; Convert turns a bucket/tank into fluid/gas. Renaming a category or currency id asks whether to propagate references, delete dangling entries, or ignore. Entry rows show quantity as small text under the name (items, fluids mB, gases mB, RF).

## Commands

### `/iska_utils_shop` (OP level 2)

- `edit` — shop JSON editor
- `reload` — reload shop configs from files
- `info` — currency/category/entry counts
- `balance` — current team balance

### `/iska_lib_team` (Iskandert's Library)

Team membership/management (create, delete, rename, leader, assistant, invite, accept, leave, info, members, list, invitations). **Not** `iska_utils_team`.

Currency admin (OP level 2):

- `currency list`
- `currency add|remove|set <currencyId> <amount> [team <name>|player <selector>]`
- `currency move <currencyId> <amount> <toTeam> [fromTeam]`

### FTB Quests (optional, Iskandert's Library 1.10+)

When **FTB Quests** is installed, Library registers:

| Type ID | Role |
|---------|------|
| `iska_lib:iska_stage` | Task / reward — Iska stages (`player` / `world` / `team` scope; reward can `remove`) |
| `iska_lib:iska_currency` | Task / reward — team shop currency balance (task checks ≥ amount; reward add/remove) |

Default icons: FTB `CONTROLLER` for stages; `iska_lib` `null_coin` texture for currencies.

Quick datapack reload for Utils `load/**`: `/iska_lib_debug reload` (requires Utils wired).
## Player Shop / AutoShop browse filters

Search row (left → right): **search bar** → **scope** (A/B/S/C) → **currency** → **visibility (H/S)**.

| Button | Letters | Meaning |
|--------|---------|---------|
| Scope | A / B / S / C | All / Buyable / Sellable / Categories (categories list only) |
| Currency | symbol or Any | Restrict to one currency |
| Visibility | **S** (default) / **H** | **S** show all browsable entries · **H** hide entries you can neither buy nor sell |

Left-click cycles forward; right-click cycles backward (visibility toggles either way).

## Configuration Files

The system uses three types of JSON files:

### 1. shop_currency.json - Currencies
Defines available currencies in the shop system.

Built-in `null_coin` ships in **Iskandert Library** at the same path as before: `data/iska_utils/load/iska_utils_shop/default_currencies.json` (Library jar may contribute Utils-namespace data). Types `iska_utils:shop_currency` and `iska_lib:shop_currency` are both accepted (legacy `iska_utils:shop_valute` too).

### Note: before version 3.1.0.0.0, type they didn't have the prefix iska_utils

```json
{
  "type": "iska_utils:shop_currency",
  "overwritable": true,
  "currencies": [
    {
      "id": "null_coin",
      "name": "shop.currency.null_coin",
      "char_symbol": "∅"
    },
    {
      "id": "emerald",
      "name": "shop.currency.emerald",
      "char_symbol": "💎",
      "priority": 10
    }
  ]
}
```

**Fields:**
- `id`: Unique identifier for the currency
- `name`: Translation key for the currency name
- `char_symbol`: Symbol displayed next to the name
- `priority`: Display order (optional, default 0). Higher value = currency shown first in GUIs and cycle buttons.

### 2. shop_category.json - Categories
Defines product categories in the shop.

```json
{
  "type": "iska_utils:shop_category",
  "overwritable": true,
  "categories": [
    {
      "id": "000_default",
      "name": "shop.category.default",
      "description": "shop.category.default.desc",
      "item": "minecraft:gold_nugget",
      "priority": 0
    },
    {
      "id": "tools",
      "name": "shop.category.tools",
      "description": "shop.category.tools.desc",
      "item": "minecraft:diamond_pickaxe",
      "priority": 10
    },
    {
      "id": "ores",
      "name": "Ores & Minerals",
      "description": "Sell/Buy Ores & Minerals",
      "item": "minecraft:emerald",
      "priority": -5
    }
  ]
}
```

**Fields:**
- `id`: Unique identifier for the category
- `name`: Translation key (also work direcly string) for the category name
- `description`: Translation key (also work direcly string) for the category description
- `item`: Item ID used as icon for the category
- `priority`: Display order (optional, default 0). Higher value = category shown first.

### 3. shop_entry.json - Shop Products
Defines specific products available in the shop.


```json
{
  "type": "iska_utils:shop_entry",
  "overwritable": true,
  "entries": [
    {
      "id": "bread_default",
      "in_category": "000_default",
      "item": "minecraft:bread",
      "item_count": 1,
      "currency": "null_coin",
      "buy": 1.0,
      "sell": 0.5,
      "priority": 0,
      "free": false
    },
    {
      "id": "diamond_pickaxe_silk",
      "in_category": "tools",
      "item": "minecraft:diamond_pickaxe[custom_name='\"Silky\"',repair_cost=1,enchantments={levels:{\"minecraft:silk_touch\":1}}]",
      "item_count": 1,
      "currency": "emerald",
      "buy": 50.0,
      "sell": 25.0,
      "priority": 10,
      "stages": [
        {
          "stage": "advanced_tools",
          "stage_type": "world",
          "is": true
        }
      ]
    }
  ]
}
```

**Fields:**
- `id`: Unique identifier for the product
- `in_category`: Category ID this product belongs to
- `type`: Resource type (`item` | `fluid` | `gas` | `other`). Optional, default `item`. **Since 3.12.0.0.0**
- `item`: Item ID / components / `#item_tag` when `type` is `item` (supports compound tags)
- `fluid`: Fluid ID or `#fluid_tag` when `type` is `fluid`. **Since 3.12.0.0.0**
- `gas`: Gas/chemical ID (no tags) when `type` is `gas`. **Since 3.12.0.0.0**
- `other`: Other resource ID (e.g. `iska_utils:rf`) when `type` is `other`. No tags. **Since 3.12.0.0.0**
- `amount`: Quantity (item count, fluid/gas mB, or RF). Default 1. **Since 3.12.0.0.0**
- `item_count`: Legacy alias for `amount` (still accepted)
- `currency`: Currency ID for this product
- `buy`: Price to buy the item
- `sell`: Price to sell the item
- `priority`: Display order within category (optional, default 0). Higher value = entry shown first.
- `free`: If true, item can be bought at no cost even when buy is 0; Buy button is shown (optional, default false).
- `stages`: Array of required stages (optional)

## Since 3.12.0.0.0 — typed entries, tags, AutoShop fluid/gas/RF

### Entry types
| `type` | Resource field | Tags `#` | Player Shop GUI | AutoShop |
|--------|----------------|----------|-----------------|----------|
| `item` (default) | `item` | Yes — **sell only** | Yes (buy/sell) | Yes |
| `fluid` | `fluid` | Yes — **sell only** | Catalog only (shown; not buy/sell — use AutoShop) | Yes |
| `gas` | `gas` | No | Catalog only (shown if Mekanism; not buy/sell — use AutoShop) | Yes (requires Mekanism) |
| `other` | `other` | No | Catalog only (shown; not buy/sell — use AutoShop) | Yes (registered ids only; first: `iska_utils:rf`) |

### Tags (`#namespace:path`)
- Valid on `item` and `fluid` selectors only.
- Tag entries cannot be bought (`buy` forced to `0`, `free` forced to `false`).
- Selling matches any inventory stack / tank fluid that belongs to the tag.

### `amount`
Generic quantity replacing `item_count` for all types. `item_count` remains a legacy alias. For `other` / RF, `amount` is RF per trade and AutoShop buffer capacity.

### AutoShop fluid/gas tanks
Tanks behave like the item encapsulated slot: capacity is one shop unit (`amount`). Auto-buy runs only when the tank is empty; if it already holds fluid/gas, no further purchase. Tooltip shows current amount only (not max capacity). Dump buttons empty tanks (content discarded). Gas dump is disabled for radioactive chemicals.

### AutoShop RF energy
When an `other` entry with `iska_utils:rf` is selected, the RF buffer capacity equals `amount`. Buy only when the buffer is empty (fills `amount` RF); sell when stored ≥ `amount` (extracts `amount`). Energy bar is under the close (X) button (8×32, like other machines); hover shows red `stored / capacity RF`. The custom RF icon is only for shop/editor/picker slots. Unknown `other` ids are rejected at load / not selectable.

### Mekanism (optional)
- Gas entries require Mekanism as an **optional** dependency (reflection bridge).
- On NeoForge **26.x**, gas support is disabled (`GAS_SUPPORT_ENABLED=false`) until Mekanism ships for that loader; gas entries are skipped at load and the gas bar is masked in the AutoShop GUI.
- On **1.21.1**, gas is enabled when Mekanism is installed.

### Examples (3.12.0.0.0+)

```json
{
  "type": "iska_utils:shop_entry",
  "overwritable": true,
  "entries": [
    {
      "id": "copper_ingots_tag",
      "in_category": "000_default",
      "type": "item",
      "item": "#c:ingots/copper",
      "amount": 1,
      "currency": "null_coin",
      "buy": 0,
      "sell": 2.0
    },
    {
      "id": "water",
      "in_category": "000_default",
      "type": "fluid",
      "fluid": "minecraft:water",
      "amount": 1000,
      "currency": "null_coin",
      "buy": 5.0,
      "sell": 2.0
    },
    {
      "id": "lava_tag",
      "in_category": "000_default",
      "type": "fluid",
      "fluid": "#minecraft:lava",
      "amount": 1000,
      "currency": "null_coin",
      "buy": 0,
      "sell": 3.0
    },
    {
      "id": "oxygen",
      "in_category": "000_default",
      "type": "gas",
      "gas": "mekanism:oxygen",
      "amount": 1000,
      "currency": "null_coin",
      "buy": 8.0,
      "sell": 4.0
    },
    {
      "id": "rf_pack",
      "in_category": "000_default",
      "type": "other",
      "other": "iska_utils:rf",
      "amount": 10000,
      "currency": "null_coin",
      "buy": 5.0,
      "sell": 2.5
    }
  ]
}
```

## Stages

Stages allow unlocking products based on player/world progress.

```json
"stages": [
  {
    "stage": "advanced_tools",
    "stage_type": "world",
    "is": true
  },
  {
    "stage": "vip_player",
    "stage_type": "player",
    "is": true
  },
  {
    "stage": "team_premium",
    "stage_type": "team",
    "is": true
  }
]
```

**Stage Types:**
- `world`: World stage (all players)
- `player`: Player stage (single player)
- `team`: Team stage (all team members)

**Fields:**
- `stage`: Stage name
- `stage_type`: Stage type (world/player/team)
- `is`: true = stage must be active, false = stage must be inactive

## Compound tag support

The `item` field supports compound tags to specify items with custom properties.

### Compound Tag Examples:

**1. Enchanted Item:**
```json
"item": "minecraft:diamond_pickaxe[enchantments={levels:{\"minecraft:silk_touch\":1,\"minecraft:efficiency\":5}}]"
```

**2. Custom Named Item:**
```json
"item": "minecraft:diamond_sword[custom_name='\"Excalibur\"',repair_cost=0]"
```

**3. Damaged Item:**
```json
"item": "minecraft:diamond_pickaxe[damage=100]"
```

**4. Item with Lore:**
```json
"item": "minecraft:diamond_helmet[custom_name='\"Magic Helmet\"',display={lore:['\"Special helmet\"','\"With magic powers\"']}]"
```

**5. Colored Item:**
```json
"item": "minecraft:leather_chestplate[display={color:16711680}]"
```

**6. Complex NBT Item:**
```json
"item": "minecraft:book[pages:['\"{\\\"text\\\":\\\"Magical spell\\\"}\"'],title:\"Spellbook\",author:\"Wizard\"]"
```

## Reloading

Reload: `/iska_lib_debug reload` (quick) or `/reload` (full). Also `/iska_utils_shop reload` for shop only.

After using **`/iska_utils_shop edit`**, prefer a full **`/reload`** so the workspace files under `011_shop_edit_work_path` are applied like other datapack/KubeJS shop JSON. The editor autosaves files but does not reload the live shop by itself.

## Overwritable

- `overwritable: false` = File cannot be overwritten by other files
- `overwritable: true` = File can be overwritten by files loaded later
- Files are processed in alphabetical order

## Subdirectory Search

The system automatically searches for files in all subdirectories of the shop directory.