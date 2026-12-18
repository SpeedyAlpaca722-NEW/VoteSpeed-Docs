# Proxy Commands

On BungeeCord and Velocity, VoteSpeed registers `/bvote` (alias `/bungvote` on BungeeCord, `/velocityvote` on
Velocity) and a proxy-side `/vote`.

## /bvote

| Command | Description |
|---|---|
| `/bvote` | Help |
| `/bvote status` | Receiver active/inactive, debug state, players online, number of backend servers |
| `/bvote reload` | Does **not** reload anything – it only tells you to restart the proxy. Config changes on the proxy always need a proxy restart. |
| `/bvote debug` | Toggle debug output of the proxy receiver |
| `/bvote info` | Version, proxy type and backend servers with player counts |

**Who may use it:**

- The console always.
- If `admin-players` in the proxy config is **not empty**, only the players listed there (by name) – the
  permission is then ignored.
- If `admin-players` is empty, players with `votespeed.admin` (needs a proxy permission plugin such as LuckPerms).

```yaml
# BungeeCord: plugins/VoteSpeed/config.yml
admin-players: ["YourName"]
```

```properties
# Velocity: plugins/votespeed/config.properties
admin-players=YourName,OtherAdmin
```

## /vote on the proxy

- If the player's current backend server runs VoteSpeed, the proxy **forwards** `/vote …` to that server – the
  player gets the normal GUI and all subcommands.
- On servers without VoteSpeed (e.g. a lobby without the plugin) the proxy shows the vote links of the sites that
  the backends sent to it. Until a backend with VoteSpeed has started, the list is empty.

See [Proxy Setup](../advanced/proxy-setup.md).
