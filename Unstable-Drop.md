# Unstable Drop (packdev)

Server config and item components for `iska_utils:unstable_drop`.

Player usage: in-game [GuideME](GuideME).

## Related

| Topic | Page |
|-------|------|
| Ancient Tablet craft | [Ancient-Tablet](Ancient-Tablet) |
| Suspicious Delivery | [Suspicious-Delivery](Suspicious-Delivery) |

## Config (`evil_things`)

| Key | Default | Description |
|-----|---------|-------------|
| `110_unstable_drop_decay_ticks` | `600` | Ticks in player inventory before decay (`0` = off) |
| `111_unstable_drop_decay_kills_player` | `false` | Kill player when a stack fully decays |

## Item behaviour

- Decay timer stored in `custom_data` (`unstable_drop_remaining_ticks`).
- **1.21.1:** model stages via item property `iska_utils:instability` and model overrides.
- **1.26:** model stages via `minecraft:custom_model_data` float index (`items/unstable_drop.json` range_dispatch).

Textures: `unstable_drop.png`, `unstable_drop_0.png`, `unstable_drop_1.png`, `unstable_drop_2.png`.
