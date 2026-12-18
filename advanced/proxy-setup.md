# Proxy Setup (BungeeCord / Velocity)

In a network the **proxy** receives the votes and forwards them to the backend servers by plugin messaging. The
backends process them (statistics, rewards, VoteParty …).

```
Vote site ──► Proxy (VoteSpeed-Bungee / VoteSpeed-Velocity, receiver on port 8192)
                 │  plugin message "votespeed:vote" (signed with the shared secret)
                 ▼
              Backend servers (VoteSpeed-Bukkit/Spigot/Folia, forwarding.method: pluginMessaging)
```

## Step 1 – Install

| Server | JAR |
|---|---|
| BungeeCord / Waterfall | `VoteSpeed-Bungee-<version>.jar` |
| Velocity | `VoteSpeed-Velocity-<version>.jar` |
| every backend | `VoteSpeed-Bukkit/-Spigot/-Folia-<version>.jar` ([Choosing your JAR](../getting-started/choosing-your-jar.md)) |

Start the proxy and the backends once so the configuration files are created.

## Step 2 – Configure the proxy

### BungeeCord – `plugins/VoteSpeed/config.yml`

```yaml
language: en
receiver:
  host: "0.0.0.0"
  port: 8192
  auto-port-finder: true
  disable-v1-protocol: false
  debug: false
  tokens:
    default: "CHANGE_ME"          # generated on first start – this is the token for the vote sites
forwarding:
  enabled: true
  method: "player"                # "player" or "all"
  channel: "votespeed:vote"
  proxy-processing: false
  secret: "a-long-random-text"    # same value on every backend
  gamemodes: {}                   # optional, see below
security:
  rate-limit: { enabled: true, max-per-minute: 20, burst-size: 5 }
  ip-whitelist: { enabled: false, ips: [] }     # e.g. ["192.168.1.*", "10.0.0.0/24"]
  replay-protection: { enabled: true, window-seconds: 60 }
  max-concurrent-connections: 50
  connection-timeout-seconds: 10
admin-players: []
notifications:
  join-notify: true               # remind players to vote when they join the network
```

### Velocity – `plugins/votespeed/config.properties`

The same options as flat keys:

```properties
language=en
receiver.host=0.0.0.0
receiver.port=8192
receiver.auto-port-finder=true
receiver.disable-v1-protocol=false
receiver.debug=false
receiver.token.default=CHANGE_ME
forwarding.enabled=true
forwarding.method=player
forwarding.channel=votespeed\:vote
forwarding.proxy-processing=false
forwarding.secret=a-long-random-text
forwarding.gamemode.lobby-1=lobby
forwarding.gamemode.citybuild-1=citybuild
security.rate-limit.enabled=true
security.rate-limit.max-per-minute=20
security.rate-limit.burst-size=5
security.ip-whitelist.enabled=false
security.ip-whitelist.ips=192.168.1.*,10.0.0.0/24
security.replay-protection.enabled=true
security.replay-protection.window-seconds=60
security.max-concurrent-connections=50
security.connection-timeout-seconds=10
admin-players=
notifications.join-notify=true
```

Proxy changes need a **proxy restart** (`/bvote reload` does not reload).

### Options

| Option | Meaning |
|---|---|
| `forwarding.method: player` | The vote goes to the server the player is on. If the player is offline: to one backend (with `gamemodes`) or to all backends. |
| `forwarding.method: all` | Every vote goes to every backend. Only useful if each backend has its **own** database. |
| `forwarding.proxy-processing` | Also process the vote on the proxy itself. Normally `false`. |
| `forwarding.secret` | Shared secret. Forwarded votes are signed; backends with the same secret accept only signed, fresh votes. |
| `forwarding.gamemodes` | Map backend server name → gamemode (see below). |
| `security.*` | Rate limit per IP, optional IP whitelist (wildcards and CIDR), replay protection, connection limits. |
| `admin-players` | Names that may use `/bvote` ([Proxy Commands](../commands/proxy-commands.md)). |

## Step 3 – Configure every backend

```yaml
# config.yml on each backend
forwarding:
  method: pluginMessaging
  pluginMessaging:
    channel: "votespeed:vote"         # same as on the proxy
    secret: "a-long-random-text"      # same as forwarding.secret on the proxy

receiver:
  port: -1                 # disable the backend's own receiver …
  auto-port-finder: false  # … (otherwise it would look for a free port)
```

> If `secret` is empty, the backend warns at startup and accepts unsigned plugin messages. Only do this if the
> backend cannot be reached except through the proxy.

## Shared database and gamemodes

If several backends share one MySQL database (shared statistics, [vote claims](../features/vote-claims.md)):

1. Use the same MySQL settings on all backends ([Database](database.md)).
2. Give each backend its gamemode in `config.yml`:
   ```yaml
   server:
     gamemode: "citybuild"
     id: "citybuild-1"
   ```
3. Map the server names (as in the proxy config) on the proxy:
   ```yaml
   forwarding:
     gamemodes:
       lobby-1: lobby
       lobby-2: lobby
       citybuild-1: citybuild
   ```

With `gamemodes` set, a vote for an **offline** player is sent to exactly one backend (the first reachable server
from the list), so it is counted once. Without `gamemodes` it is sent to all backends – with a shared database that
would count it several times.

Enable `top-voter-rewards` on one backend only when the database is shared.

## Step 4 – Vote sites

Enter on the vote site:

- address: the **proxy** IP/domain
- port: the proxy receiver port (default 8192)
- v2 token: `tokens.default` (Bungee) / `receiver.token.default` (Velocity)
- or v1 public key: `rsa/public.key` in the proxy plugin folder

## Step 5 – Check

- Proxy console at startup: receiver started on the port, forwarding active.
- Backend console at startup: forwarding active on the channel.
- On a vote: the proxy logs `Vote for <player> from <site>` and where it was forwarded, the backend logs
  `Vote received from the proxy: …` and then the processed vote.

## /vote on the proxy

Backends send their vote sites to the proxy when a player joins. On a backend with VoteSpeed `/vote` is forwarded
to that backend; on servers without VoteSpeed the proxy shows the synced vote links.

## Limitations of plugin messaging

- A plugin message can only be delivered to a backend that has **at least one player online**. Votes for offline
  players are therefore only delivered to backends with players. There is no queue on the proxy.
- The proxy needs the player to be online on the network to send the vote to "the player's server".

## Hosting panels (Pterodactyl etc.)

The receiver port must be allocated to the **proxy** container and reachable from the internet. If the panel only
allows assigned ports, add the port as an extra allocation and set `receiver.port` to it. Keep
`receiver.host: 0.0.0.0`.

## Troubleshooting

| Problem | Check |
|---|---|
| Vote site reports "connection refused" | proxy port open/allocated? correct IP? `/bvote status` shows the receiver active? |
| Proxy receives votes, backend does nothing | backend `forwarding.method: pluginMessaging`? same channel? same secret? a player online on that backend? |
| Backend logs "Message rejected" | secrets differ, or the clocks of proxy and backend differ by more than 2 minutes |
| Votes counted twice with a shared database | set `forwarding.gamemodes` on the proxy and `server.gamemode` on the backends; do not use `method: all` |
| Port already in use | another plugin (NuVotifier) uses it – remove it or change the port; `auto-port-finder` tries the next 9 ports |
