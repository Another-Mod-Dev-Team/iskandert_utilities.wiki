# Suspicious Delivery

**Requires Iskandert's Utilities `3.4.0.0.0` or newer** (not present in earlier mod releases).

## Related

| Topic | Page |
|-------|------|
| Ancient Tablet & Ancient Table | [Ancient-Tablet-and-Table](Ancient-Tablet-and-Table) |

**Suspicious Delivery** (`iska_utils:suspicious_delivery`) is a consumable item that grants a random reward when used. Pack developers configure the loot table via datapack; obtaining (Wandering Trader drop and trade) is handled by the mod.

## Obtaining (vanilla integration)

| Source | Behavior |
|--------|----------|
| **Wandering Trader — trade** | Listed in the `wandering_trader/uncommon` trade pool (`data/iska_utils/villager_trade/wandering_trader/suspicious_delivery_12.json` … `_16.json`). Cost: **12 emeralds** (datapack), up to **8** uses per offer. |
| **Wandering Trader — fallback trade** | If a trader spawns without a Suspicious Delivery offer from datapacks, the mod **injects** one offer (12–16 emeralds, 8 uses). At most **one** Suspicious Delivery trade per trader (duplicates are removed). |
| **Wandering Trader — drop** | **50%** chance to drop one Suspicious Delivery when the trader is killed. |
| **Mimic (optional)** | If the **Artifacts** mod is loaded, a **5%** loot pool on the Mimic can drop one item from tag `iska_utils:curio_compat/mimic` (default: `suspicious_delivery` only). Artifacts inside the **Suspicious Delivery** are **not** dropped directly by the Mimic. |

Tooltip lines (lang keys):

- `tooltip.iska_utils.suspicious_delivery.obtaining0` — dropped by Wandering Trader
- `tooltip.iska_utils.suspicious_delivery.obtaining1` — traded by Wandering Trader
- `tooltip.iska_utils.suspicious_delivery.obtaining2` — optional Mimic line (only when Artifacts is loaded)

## Using the item

- **Use** (right-click): server picks **one** weighted entry from the loaded definition, runs all actions in that entry’s `do` list, then **consumes** one item from the stack.
- Items are dropped at the player’s position (`drop` action). Messages use the same `message` format as [Command Items](Command-Items#message-action).
- If no definition is loaded or all weights are zero, the item is still consumed but nothing is granted.

## Datapack location

Place JSON under:

```text
data/<namespace>/load/iska_utils_suspicious_delivery/
```

Or a flat file under `data/<namespace>/load/` with `"type": "iska_utils:suspicious_delivery"` (routed by type).

**Reload:** `/iska_utils_debug reload` or `/reload`.

**Important:** Only **one** definition file is kept at runtime — the last matching file in datapack load order **replaces** the entire table (entries are **not** merged across files). Use a single file or namespace priority you control.

## JSON format

```json
{
  "type": "iska_utils:suspicious_delivery",
  "overwritable": true,
  "entries": [
    {
      "weight": 1,
      "luck": 0,
      "do": [
        { "drop": "iska_utils:drop_of_entropy" }
      ]
    },
    {
      "weight": 3,
      "luck": 0,
      "do": [
        { "message": {
          "target": "@s",
          "distance": 0,
          "color": "#FFD700",
          "in": "action_bar",
          "text": "message.suspicious_delivery.mining_equitizer"
        }},
        { "drop": "iska_utils:mining_equitizer" }
      ]
    }
  ]
}
```

### Root fields

| Field | Description |
|-------|-------------|
| `type` | Must be `iska_utils:suspicious_delivery` |
| `overwritable` | Optional; same semantics as other load JSON (default generation / overwrite protection) |
| `entries` | Array of loot entries (preferred key) |
| `entrities` | Legacy alias for `entries` (typo kept for backward compatibility) |

### Entry fields

| Field | Default | Description |
|-------|---------|-------------|
| `weight` | `0` | Relative weight. Entries with `weight ≤ 0` are skipped in the roll total. |
| `luck` | `0` | Signed tier for fortune / unluck rerolls (see below). |
| `jeimode` | `show` | JEI display: `show`, `hidden`, or `mask`. |
| `stages` | `[]` | Entry must pass these stages before it can be rolled (same as [Command Items](Command-Items)). |
| `stages_logic` | `AND` | `AND`, `OR`, `DEF_AND`, or `DEF_OR`. |
| `mods` | — | **3.5.0.0.0+** Load-time gate (see [Mod conditions](#mod-conditions-3500000)). |
| `mods_logic` | — | **3.5.0.0.0+** `DEF_AND` / `DEF_OR` for `mod_conditions` in `if` blocks. |
| `do` | `[]` | Ordered script actions when this entry wins. |

### Actions in `do`

Same action types as command items (`execute`, `message`, `delay`, `if`, per-action `stages`). Suspicious Delivery also supports:

| Action | JSON | Description |
|--------|------|-------------|
| **Drop** | `{ "drop": "namespace:item_id" }` | Spawns one item entity at the player (optional — entries can be message/command only). |
| **Message** | `{ "message": { ... } }` | See [Command Items — Message action](Command-Items#message-action). |
| **Execute** | `{ "execute": "..." }` | Runs as the player (`@s`, `~ ~ ~`). Command text is passed through unchanged. |
| **Delay** | `{ "delay": 20 }` | Waits N ticks before the next action (async per player). |

`item: delete/consume/...` actions are ignored with a log warning.

### `jeimode` and JEI

Same layout as **[Factory](Factory)**: one input slot (**Suspicious Delivery**) and a **9×3** output grid per page (up to **27** visible entries per JEI page; extra pages if needed).

- **show** — one grid slot per entry; if `do` has several `drop` actions, they **alternate in that same slot** (`addItemStacks`).
- **hidden** — not shown in the grid; `weight` still counts in the percentage denominator.
- **mask** — **wins over drops**; that slot always shows `iska_utils:suspicious_delivery_undefined`.

Per-slot tooltip: `30.0%` (one decimal) and optional `luck: <value>` when `luck ≠ 0`.

### Luck reroll (Fortune / Unluck)

While opening a **Suspicious Delivery**, the player’s **Luck** and **Bad Luck** effects adjust the weighted roll:

- **Net** = `(LUCK level) − (UNLUCK level)` where level = amplifier + 1 (0 if absent).

**Fortune** (`net ≥ 0`):

| Phase | Reroll chance if entry `luck` below threshold |
|-------|--------------------------------------------------|
| Tier 1 | `min(50, 30 + net×5)%` while `luck < 0` |
| Tier 2 (net ≥ 5) | `min(100, 50 + (net−4)×10)%` while `luck < 0` |
| Tier 3 (net ≥ 10) | Reroll until `luck ≥ 1000` (max 64 tries) |
| Tier 4 | Reroll until `luck ≥ 10000` (max 64 tries) |

**Unluck** (`net < 0`): symmetric with `effective = −net`, rerolling while `luck > 0` and toward `luck ≤ −1000` / `≤ −10000`.

If no entry in the pool reaches the forced threshold, the current pick is kept (debug log).

### Example: nested Suspicious Delivery

```json
{
  "weight": 2,
  "luck": 0,
  "jeimode": "show",
  "do": [
    { "message": { "target": "@s", "in": "action_bar", "text": "message.iska_utils.suspicious_delivery.nested" } },
    { "drop": "iska_utils:suspicious_delivery" }
  ]
}
```

### Example: bomb (`jeimode: mask`, `luck: -10`)

Use these **exact** execute strings (do not alter NBT or selectors):

```json
{
  "weight": 3,
  "luck": -10,
  "jeimode": "mask",
  "do": [
    { "message": { "target": "@s", "in": "action_bar", "text": "message.iska_utils.suspicious_delivery.bomb_tickle" } },
    { "delay": 20 },
    { "message": { "target": "@s", "in": "action_bar", "color": "#FF0000", "text": "message.iska_utils.suspicious_delivery.bomb_alarm" } },
    { "execute": "summon tnt ~ ~ ~ {fuse:5000, Tags:[\"fake_tnt\"]}" },
    { "delay": 100 },
    { "execute": "kill @e[type=tnt,tag=fake_tnt]" },
    { "message": { "target": "@s", "in": "action_bar", "text": "message.iska_utils.suspicious_delivery.bomb_clock" } },
    { "drop": "minecraft:clock" }
  ]
}
```

## Default loot table (mod jar)

Built-in `data/iska_utils/load/iska_utils_suspicious_delivery/suspicious_delivery.json` includes:

- `drop_of_entropy` (`luck: 10000`)
- Artifacts `luck` 100–1200 (weight **100**, `cursed_candle` **75**); nested **85**; bomb (mask) **50**; **Arcane Dictionary** **50** / `luck: 30`; entropy **30** (rarest by weight among scripted outcomes)
- Nested Suspicious Delivery (`luck: 0`, drops another `suspicious_delivery`)
- Bomb entry above (`luck: -10`, `jeimode: mask`)

Override by adding your own file in a datapack with the same `type`; ensure it is the winning file if multiple packs define one.

## Localization

Add keys under `assets/<namespace>/lang/` for any `message` actions, for example:

```json
"message.suspicious_delivery.mining_equitizer": "Mining Equitizer found"
```

## Mod conditions (3.5.0.0.0+)

**Requires Iskandert's Utilities `3.5.0.0.0` or newer.**

Two levels, shared with other load JSON systems:

### Load-time gate

When `mods` is present **without** `mods_logic: DEF_AND` / `DEF_OR`, **every** mod condition must pass at load time (implicit AND). Entries that fail are **excluded from the pool** (no ghost weight in rolls or JEI).

```json
{
  "weight": 50,
  "mods": [{ "mod": "artifacts", "is": true }],
  "do": [{ "drop": "artifacts:everlasting_beef" }]
}
```

| Field | Description |
|-------|-------------|
| `mod` | NeoForge mod ID (e.g. `artifacts`, `kubejs`) |
| `is` | `true` = mod must be loaded; `false` = mod must **not** be loaded (default `true`) |

### Deferred `if` checks

When `mods_logic` is `DEF_AND` or `DEF_OR`, `mods` does **not** filter at load. Use `mod_conditions` inside `if` blocks (parallel to `conditions` for stages). If both are present, **both** groups must pass (AND between stage and mod groups).

```json
{
  "mods_logic": "DEF_AND",
  "mods": [
    { "mod": "kubejs", "is": true },
    { "mod": "custommachinery", "is": true }
  ],
  "do": [{
    "if": [
      { "mod_conditions": [0, 1] },
      { "execute": "kubejs reload server-scripts" },
      { "execute": "custommachinery reload" }
    ]
  }]
}
```

Inside each group, `DEF_AND` requires all listed indices; `DEF_OR` requires at least one.

## Related

- **Optional Mimic drop:** tag `iska_utils:curio_compat/mimic` (Dev) — see [Home — Configurable Tags](Home#configurable-tags). Default tag value is only `suspicious_delivery`.
- **Command items** (same `message` action): [Command-Items](Command-Items)
