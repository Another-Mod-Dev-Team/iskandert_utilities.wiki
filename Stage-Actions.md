# Stage Actions

When a stage is added or removed, actions in this directory can run commands.

## File format

```json
{
  "type": "iska_utils:stage_actions",
  "overwritable": false,
  "actions": [
    {
      "id": "gamemode_on_stage",
      "onCall": true,
      "onAdd": true,
      "onRemove": true,
      "stages_logic": "DEF_OR",
      "stages": [
        {"stage_type": "player", "stage": "player", "is": true},
        {"stage_type": "player", "stage": "admin", "is": true}
      ],
      "if": [
        {"conditions": [0], "do": [{"execute": "gamemode adventure @p"}, {"delay": 10}, {"execute": "tellraw @p \"Hello!\""}]},
        {"conditions": [1], "do": [{"execute": "gamemode creative @p"}]}
      ]
    },
    {
      "id": "vip_removed",
      "onCall": true,
      "onAdd": false,
      "onRemove": true,
      "stages_logic": "AND",
      "stages": [{"stage_type": "player", "stage": "vip", "is": false}],
      "do": [{"execute": "gamemode survival @p"}]
    }
  ]
}
```

## Fields

- `type`: Must be **iska_utils:stage_actions** [required]
- `overwritable`: Reserved for future use (optional)
- `actions`: Array of action definitions [required]

### Action fields

- `id`: Unique identifier for this action (required). Used by `/iska_utils_stage action` command.
- `onCall`: Can be triggered by `/iska_utils_stage action` command (default: true). Use false to only allow add/remove triggers.
- `onAdd`: Run when stage is added (default: true)
- `onRemove`: Run when stage is removed (default: true)
- `stages_logic`: AND, OR, DEF_AND, DEF_OR (same as command macros)
- `stages`: Array of stage conditions that define which stage change triggers this action
- `do`: Array of actions to run: `{"execute": "command"}` or `{"delay": ticks}`
- `if`: Array of branches `{"conditions": [indices], "do": [actions]}` for conditional execution

Configurations are loaded at server startup. Reload: `/iska_utils_debug reload` (quick) or `/reload` (full).
