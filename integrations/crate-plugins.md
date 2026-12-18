# External Crate Plugins

VoteSpeed has its own [crate system](../crates/overview.md). If you already use CrazyCrates or PhoenixCrates, vote
rewards can give their keys with a prefix.

| Plugin | Prefix | Command VoteSpeed runs | Hook |
|---|---|---|---|
| [CrazyCrates](https://www.spigotmc.org/resources/crazycrates.17599/) | `[crate] <args>` | `crazycrates give virtual <player> <args>` | `hooks.crazycrates.enabled` |
| [PhoenixCrates](https://www.spigotmc.org/resources/phoenixcrates.81523/) | `[phoenixcrate] <id> [amount]` | `crates giveKey <id> <player> <amount>` (amount default 1) | `hooks.phoenixcrates.enabled` |

```yaml
# rewards.yml
rewards:
  crate-reward:
    commands:
      - "[crate] vote 1"            # 1 virtual key for the CrazyCrates crate "vote"
  phoenix-reward:
    commands:
      - "[phoenixcrate] votecrate 1"
```

## Notes

- The crate name/id must exist in the crate plugin.
- The prefixes work in all vote reward sections (rules, lootbag, claims, VoteParty, lucky vote, milestones,
  top voters, shop), but not in PinataParty rewards and crate reward commands. There use the plugin's command, e.g.
  `crazycrates give virtual %player% vote 1`.
- If the plugin is missing or its hook is disabled, the console warns and the line is skipped.
- For VoteSpeed's own crates use `crate admin key give <key> %player% <amount>` – it works everywhere because it is a
  normal console command.
- `crates.yml → enabled: false` only disables VoteSpeed's own crates; the external crate hooks are not affected.
