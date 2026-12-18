# Quick Start

This guide takes a single Paper/Spigot/Folia server from installation to the first rewarded vote.

![The vote GUI (/vote)](../assets/img/vote-gui.png)

## 1. Install and start

Put the JAR into `plugins/`, start the server, stop it again (or keep it running and use `/vote admin reload` later).

## 2. Add your vote links – `sites.yml`

Only sites with a non-empty `voteUrl` are shown to players.

```yaml
sites:
  - serviceName: "TopG"            # must match the service name the vote site sends
    displayName: "&eTopG"
    voteUrl: "https://topg.org/minecraft-servers/server-123456"
    cooldown-hours: 24
```

`serviceName` must be **exactly** the name the vote site sends with each vote (case-insensitive). If you are unsure,
enable `receiver.debug: true`, send a test vote and look at the console. Details: [Vote Sites](../configuration/sites.md).

## 3. Define the reward – `rewards.yml`

```yaml
rewards:
  default:
    type: normal
    chance: 100
    player-message: "&aThanks for voting on &e%service%&a!"
    broadcast-message: "&e%player% &7voted on &e%service%&7!"
    commands:
      - "give %player% diamond 2"
      - "[money] 250"
```

`[money]` needs Vault/VaultUnlocked and an economy plugin. All reward options: [Rewards](../configuration/rewards.md).

## 4. Reload

```
/vote admin reload
```

## 5. Connect the vote site

Enter your IP, `receiver.port` (default `8192`) and the token from `config.yml` → `receiver.tokens.default` on the
vote site. Make sure the port is open (see [Installation](installation.md#step-3-open-the-receiver-port)).

## 6. Test

- **In-game simulation** (no network involved): `/vote admin simulate <player> TopG`
  The player must have joined the server at least once.
- **Real network test**: use the vote site's own "test vote" button or an online Votifier tester with your IP,
  port and token. The console logs every processed vote.

The player receives the reward, the vote message and – if they have vote broadcasts enabled – everybody sees the
broadcast.

## 7. What players use

| Command | Effect |
|---|---|
| `/vote` | Vote GUI (or clickable links, see `vote-command.open-gui`) |
| `/vote next` | When each site can be voted on again |
| `/vote stats` | Own statistics |
| `/vote top monthly` | Top voters of the month |
| `/vote shop` | Spend vote points |

All commands: [Player Commands](../commands/player-commands.md).

## Next steps

- Points and shop: [Vote Points & Shop](../features/vote-points-and-shop.md)
- Community goal: [VoteParty](../features/voteparty.md) or [PinataParty](../pinata/overview.md)
- Crates as vote rewards: [Crates Overview](../crates/overview.md)
- Several servers: [Database](../advanced/database.md), [Proxy Setup](../advanced/proxy-setup.md)
