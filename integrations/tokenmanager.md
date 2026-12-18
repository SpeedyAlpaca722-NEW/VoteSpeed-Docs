# TokenManager

With [TokenManager](https://www.spigotmc.org/resources/tokenmanager.8610/) installed, vote rewards can give tokens.

```yaml
# config.yml
hooks:
  tokenmanager:
    enabled: true
```

## Syntax

```
[tokens] <amount>
```

VoteSpeed runs `tokenmanager give <player> <amount>` as a console command.

```yaml
# rewards.yml
rewards:
  token-bonus:
    commands:
      - "[tokens] 50"
    player-message: "&aYou received &e50 Tokens&a!"
    chance: 100
```

## Notes

- `[tokens]` works in all vote reward sections. In PinataParty rewards and crate reward commands use the command
  directly: `tokenmanager give %player% 100`.
- If TokenManager is missing or the hook is disabled, the console prints a warning and the line is skipped.
