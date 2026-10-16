# Messages.json

All of the mod's chat messages. Located at `config/DexRewards/messages.json`.

> [!NOTE]
> - All text uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting, e.g. `<green>`, `<bold>`, `<#FF66C4>`.
> - Every placeholder is listed on the [Placeholders](Placeholders) page.
> - Missing keys are added with their default values the next time the file loads.

<details>
<summary>📄 Full default file</summary>

```json
{
  "prefix": "<dark_gray>[<blue>DexRewards<dark_gray>]",
  "rewards_to_claim": "%prefix% <gray>You have rewards to claim from the %dex_type% dex!",
  "reward_claimable": "%prefix% <gray>You can claim the %group_name% rewards from the %dex_type% dex!",
  "rewards_claimed": "%prefix% <gray>You've claimed rewards for %group_name%!",
  "reset_command_sender": "%prefix% <gray>You've reset %player%'s %dex_type% dex reward progress!",
  "reset_command_target": "%prefix% <gray>Your %dex_type% dex reward progress has been reset!",
  "update_command": "%prefix% <gray>You've updated the pokedex reward progress of %player%",
  "reload_command": "%prefix% <gray>Reloaded!"
}
```
</details>

## Fields

The "Placeholders" column lists which placeholder groups each message can use, besides `%prefix%`. See [Where Each Group Works](Placeholders#where-each-group-works).

| Field | Sent To | Sent When | Placeholders |
|---|---|---|---|
| `prefix` | — | Text used by `%prefix%`. | — |
| `rewards_to_claim` | The player | New rewards became claimable in a dex type. Sent once per dex type, after the `reward_claimable` messages. | Dex Type, Player |
| `reward_claimable` | The player | A reward group became claimable. Sent once per group. | Dex Type, Player, Reward Group |
| `rewards_claimed` | The player | The player claimed a group in the rewards GUI. | Dex Type, Player, Reward Group |
| `reset_command_sender` | Whoever ran the command | `/dex reset` finished. | Dex Type, Player *(the reset player)* |
| `reset_command_target` | The reset player | `/dex reset` finished. | Dex Type, Player |
| `update_command` | Whoever ran the command | `/dex update` finished. | Dex Type *(default)*, Player *(the updated player)* |
| `reload_command` | Whoever ran the command | `/dex reload` finished. | Dex Type *(default)* |

Changes apply with `/dex reload`.

## See Also
- [Placeholders](Placeholders): every placeholder available in this file.
- [How-It-Works](How-It-Works#unlocking-and-claiming-rewards): when rewards become claimable.
