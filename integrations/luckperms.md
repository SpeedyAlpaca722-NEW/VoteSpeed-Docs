# LuckPerms

With [LuckPerms](https://luckperms.net/) installed, vote rewards can give groups and (temporary) permissions with the
`[luckperms]` prefix. VoteSpeed uses the LuckPerms API directly.

```yaml
# config.yml
hooks:
  luckperms:
    enabled: true
```

## Syntax

| Reward command | Effect |
|---|---|
| `[luckperms] group <group> <duration>` | temporary group |
| `[luckperms] group <group>` | permanent group |
| `[luckperms] permission <node> <duration>` | temporary permission (a duration is **required**) |

```yaml
# rewards.yml
rewards:
  streak-vip:
    condition:
      min-streak: 7
    commands:
      - "[luckperms] group vip 24h"
    player-message: "&6Streak bonus! &eVIP for 24 hours!"
  fly-vote:
    commands:
      - "[luckperms] permission essentials.fly 1h"
    chance: 25
```

## Durations

| Format | Meaning |
|---|---|
| `30s` | 30 seconds |
| `45m` | 45 minutes |
| `12h` | 12 hours |
| `7d` | 7 days |
| `48` | a plain number = hours |

Anything else (for example `1w`) is treated as **24 hours**. Use `7d` for a week.

## Notes

- Works for offline players too (prefix commands run immediately, also when the voter is offline).
- The prefix works in all vote reward sections. In PinataParty rewards and crate reward commands use LuckPerms
  commands, e.g. `lp user %player% parent addtemp vip 7d`.
- VoteSpeed adds the node as it is; an already existing temporary group/permission is not extended.
- If LuckPerms is missing or `hooks.luckperms.enabled: false`, the console warns and the command is skipped.
