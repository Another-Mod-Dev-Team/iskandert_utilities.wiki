# Shop System

Complete shop system with team support, multiple currencies, categories and stages.

Starting with version of Iskandert's Utilites 3.1.0.0.1 & Iskandert's Library 1.1.0.0.1, the iska_utils_debug/iska_utils_library hand command provides the exact, working syntax for cases involving NBT/CompoundTag for items.

## Configuration Files

The system uses three types of JSON files:

### 1. shop_currency.json - Currencies
Defines available currencies in the shop system.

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
      "char_symbol": "💎"
    }
  ]
}
```

**Fields:**
- `id`: Unique identifier for the currency
- `name`: Translation key for the currency name
- `char_symbol`: Symbol displayed next to the name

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
- `item`: Item ID (supports compound tags)
- `item_count`: Number of items in the stack
- `currency`: Currency ID for this product
- `buy`: Price to buy the item
- `sell`: Price to sell the item
- `priority`: Display order within category (optional, default 0). Higher value = entry shown first.
- `free`: If true, item can be bought at no cost even when buy is 0; Buy button is shown (optional, default false).
- `stages`: Array of required stages (optional)

## 🎯 Stage System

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

## 🏷️ Compound Tag Support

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

Reload: `/iska_utils_debug reload` (quick) or `/reload` (full). Also `/iska_utils_shop reload` for shop only.

## Overwritable System

- `overwritable: false` = File cannot be overwritten by other files
- `overwritable: true` = File can be overwritten by files loaded later
- Files are processed in alphabetical order

## Subdirectory Search

The system automatically searches for files in all subdirectories of the shop directory.