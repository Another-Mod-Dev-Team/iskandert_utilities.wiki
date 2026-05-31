# Arcane Dictionary (Arcane Tome)

**Requires Iskandert's Utilities `3.5.0.0.0` or newer.**

The **Arcane Dictionary** (`iska_utils:arcane_dictionary`) is a **cursed Curio** (belt or charm slot) that stores random **arcane traits** (levels I–V). Players reroll traits with **XP**; active traits consume **entropy charges** absorbed automatically from inventory while **exactly one** dictionary is equipped in **Curios**.

Pack authors configure **which traits appear in the pool**, their **weights**, **luck bias**, **entropy upkeep**, and **reroll catalysts**. **How each trait behaves in gameplay is implemented in the mod** — datapacks cannot add new trait logic without a code update.

## Related

| Topic | Page |
|-------|------|
| Drop of Entropy | [Ancient-Tablet-and-Table](Ancient-Tablet-and-Table) (entropy chain) |
| Suspicious Delivery | [Suspicious-Delivery](Suspicious-Delivery) |
| Entropy materials (player guide) | in-game Patchouli / guides |

## Obtaining (default mod jar)

| Source | Notes |
|--------|--------|
| **Suspicious Delivery** | Pool entry: `weight: 50`, `luck: 30`, `jeimode: show` — same **weight** as the fake bomb entry (`weight: 50`); lower `luck` than top artifacts, so **Luck** potions reroll toward higher-`luck` rewards. |
| **Recycling** | Tag `iska_utils:delivery_recycle` — one **Drop of Entropy** via crafting table or **Factory**. |

---

## Datapack vs mod

| Area | Datapack | Mod (code) |
|------|----------|------------|
| Trait **pool** (which traits can roll) | Yes — `entries[]` | Default pool shipped in mod jar |
| Per-trait **weight**, **luck**, **ent_cha**, **color**, **cat**, **only_curio** | Yes | — |
| **Catalyst** specs (`item_id` or `#tag`) | Yes | Matching logic only |
| **Mod load gate** (`mods`, **3.5.0.0.0+**) | Yes | — |
| **Trait gameplay** (damage, armor, potions, XP, etc.) | **No** — needs `ArcaneDictionaryEffect` in mod | 15 built-in traits (see below) |
| **Reroll** (XP cost, trait count/level curves) | **No** | Server config |
| **Per-trait strength** (Glass Skin reflect, Agility speed, etc.) | **No** | Server config |
| **Entropy fuel** (absorb drops, max storage, upkeep every 5 s) | **No** | Server config + hardcoded behaviour |
| **Two+ dictionaries equipped** → all traits disabled | **No** | Hardcoded |
| Curios slot, item, tooltip, JEI category | **No** | Mod assets |
| Lang / display names for traits | Datapack can reference custom `enchant` IDs, but **no effect** unless mod registers them | Built-in lang for `iska_utils:*` traits |

**Stages:** not supported. This load JSON does not use `stages`, `stages_logic`, or `mod_conditions` in `if` blocks — only the **`mods`** load-time gate (see below).

**Important:** An `enchant` entry is **ignored at reroll time** unless the mod registers an effect for that ID. Unknown IDs are skipped (logged at upkeep lookup).

---

## Datapack location

```text
data/<namespace>/load/<any_subdirectory>/
```

Every JSON file anywhere under `data/<namespace>/load/` whose root `"type"` is `iska_utils:arcane_dictionary` is loaded. You can split pools across folders (e.g. `load/iska_utils_arcane_dictionary/`, `load/my_pack_arcane/`, or flat `load/traits.json`).

**Reload:** `/reload` or `/iska_utils_debug reload` (Arcane Dictionary pool is included).

**Merge behaviour:** All matching files from all namespaces and subfolders are merged; every `entries[]` array is **appended** into one runtime pool (same pattern as Factory / Ancient Tablet — **not** last-wins per trait ID).

There is **no** config key to restrict the load folder — all subdirectories are scanned automatically.

**Not in datapack:** player **stages** (`stages` / `stages_logic`) — use other load systems (Command Items, Suspicious Delivery, etc.) if you need stage-gated content.

---

## JSON format

Root:

```json
{
  "type": "iska_utils:arcane_dictionary",
  "entries": [
    {
      "weight": 40,
      "luck": 15,
      "enchant": "iska_utils:lucky",
      "ent_cha": 0,
      "only_curio": false,
      "cat": ["#c:gems/lapis"],
      "color": "55FF55"
    }
  ]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | Must be `iska_utils:arcane_dictionary` |
| `entries` | Yes | Array of trait pool entries (alias `entrities` accepted, typo compat) |
| `weight` | No (default `0`) | Relative weight for random pool picks. Higher = more common. |
| `luck` | No (default `0`) | Bias for luck rerolls. Negative = “unlucky” side; positive = “lucky” side. Influenced by vanilla Luck / Bad Luck on the player. |
| `enchant` | Yes | Trait ID (`namespace:path`). Must match a **mod-registered** effect. |
| `ent_cha` | No (default `-1`) | Entropy charges drained **per trait level every 5 seconds** while active. `-1` = use the mod’s default for that trait. `0` = free upkeep. |
| `only_curio` | No (default `true`) | When `false`, the trait can apply while the dictionary is carried in inventory (not only when equipped in Curios). |
| `color` | No (default aqua) | Trait name colour as **6-digit hex RGB** (`RRGGBB` or `#RRGGBB`). Used in **JEI title** and **dictionary tooltip** (normal + Shift brief). |
| `cat` | No | Reroll **catalysts** (offhand while shift-rerolling). Each string is `namespace:item:weight` or `#namespace:tag:weight`. The trailing **`:weight`** is added to that trait’s pool weight during the reroll (does **not** guarantee it). One catalyst item is consumed per reroll. JEI and Shift tooltip show the **resulting pick chance** with the best matching catalyst. |
| `mods` | No | **3.5.0.0.0+** Load-time gate only (see [Mod conditions](#mod-conditions-3500000)). |

### Mod conditions (3.5.0.0.0+)

**Requires Iskandert's Utilities `3.5.0.0.0` or newer.**

Arcane Dictionary trait entries support **load-time** mod gating only (no `mods_logic` / `mod_conditions` in this system):

```json
{
  "weight": 10,
  "mods": [{ "mod": "artifacts", "is": true }],
  "enchant": "iska_utils:lucky"
}
```

If any mod condition fails, the entry is **excluded from the merged pool** at load. All conditions in `mods` must pass (implicit AND). Deferred `if` checks are not used here.

### Catalyst examples

```json
"cat": ["minecraft:golden_apple:10"]
"cat": ["#c:gems/lapis:12"]
"cat": ["#c:ender_pearls:4", "minecraft:phantom_membrane:8"]
```

Tags use the same `#id` syntax as elsewhere in Iska Utils datapacks.

---

## Built-in traits (mod-implemented)

These `enchant` IDs have gameplay code in the mod. Datapacks may re-weight, recatalyst, or change upkeep; **cannot redefine mechanics in JSON alone**.

| `enchant` ID | Summary |
|--------------|---------|
| `iska_utils:glass_skin` | Reflects magic damage; extra self damage when hit |
| `iska_utils:lucky` | Applies vanilla Luck |
| `iska_utils:unlucky` | Applies vanilla Bad Luck |
| `iska_utils:stone_skin` | Flat armor bonus per level |
| `iska_utils:entropy_shell` | Armor toughness bonus; reduced max HP per level |
| `iska_utils:agility` | Movement speed (no Speed potion icon) |
| `iska_utils:blood_ledger` | Regeneration at low HP |
| `iska_utils:void_thorns` | Magic thorns on attackers |
| `iska_utils:execution_line` | Bonus vs low-HP targets |
| `iska_utils:entropy_blade` | Partial armor bypass on your hits |
| `iska_utils:martyr_script` | Increased dealt and taken damage |
| `iska_utils:recall_of_knowledge` | Bonus XP from orbs |
| `iska_utils:phase_mismatch` | Chance to negate hits |
| `iska_utils:shifting_power` | Periodically rotates through another positive pool trait |
| `iska_utils:entropy_overflow` | Lowers other traits’ upkeep; reduces max HP |

Removing an entry from the datapack removes it from rolls. Adding a **new** `enchant` ID requires a mod release that registers that effect.

---

## Player-facing behaviour (mod-only, for context)

Not configurable via datapack:

| Mechanic | Behaviour |
|----------|-----------|
| Equip | Exactly **one** dictionary in Curios → traits apply. **Two or more** → **no** trait effects. |
| First obtain | Traitless dictionaries auto-roll once (free level-1 quality reroll). |
| Reroll | Main hand + **Shift + use**. Consumes XP. Quality scales trait **count** and **level** (I–V). |
| Catalyst reroll | Matching item in **offhand** adds the configured **weight bonus** (`:weight` suffix in `cat`) to linked traits during the reroll. JEI shows the **new pick chance** per catalyst. Consumes **one** catalyst item per reroll. Does **not** guarantee the trait. |
| Entropy | With **exactly one** dictionary in **Curios**, automatically absorbs **Drops of Entropy** from **inventory** (not Curios slots). Traits drain stored entropy every **5 seconds** by upkeep. |
| Luck integration | Pool `luck` + vanilla Luck/Bad Luck can reroll low/high entries before final pick. |

---

## JEI

Category **`jei.iska_utils.arcane_dictionary`** (catalyst item: Arcane Dictionary). Lists each pool trait with effect description, weight/luck meta, and **reroll catalyst** slots (tags cycle all tag members). Requires JEI + mod **3.5.0.0.0+**.

---

## Example: slim pool for a pack

```json
{
  "type": "iska_utils:arcane_dictionary",
  "entries": [
    {
      "weight": 50,
      "luck": 10,
      "enchant": "iska_utils:lucky",
      "ent_cha": 0,
      "cat": ["#c:gems/lapis:12"]
    },
    {
      "weight": 50,
      "luck": -10,
      "enchant": "iska_utils:unlucky",
      "ent_cha": 0,
      "cat": ["minecraft:poisonous_potato:12"]
    },
    {
      "weight": 20,
      "luck": 0,
      "enchant": "iska_utils:stone_skin",
      "ent_cha": 8
    }
  ]
}
```

Place under `data/mypack/load/iska_utils_arcane_dictionary/traits.json` (or any `load/` subfolder). Reload. Entries **merge** with other packs’ files.
