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
| BungeeCord | `VoteSpeed-Bungee-<version>.jar` |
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
  queue:                          # votes that cannot be delivered yet, see "Vote queue" below
    enabled: true
    max-per-server: 500
    max-age-minutes: 1440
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
forwarding.queue.enabled=true
forwarding.queue.max-per-server=500
forwarding.queue.max-age-minutes=1440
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

Proxy config changes are applied with **`/bvote reload`** (no proxy restart needed), see
[Reload](#reload) below.

### Options

| Option | Meaning |
|---|---|
| `forwarding.method: player` | The vote goes to the server the player is on. If the player is offline: to one backend (with `gamemodes`) or to all backends. |
| `forwarding.method: all` | Every vote goes to every backend. Only useful if each backend has its **own** database. |
| `forwarding.proxy-processing` | Reserved, currently has **no effect**: the proxy never processes votes itself. Leave it `false`. |
| `forwarding.secret` | Shared secret. Forwarded votes are signed; backends with the same secret accept only signed, fresh votes and reject a repeated signature. |
| `forwarding.queue.*` | Queue for votes that cannot be delivered yet (see [Vote queue](#vote-queue)). |
| `forwarding.gamemodes` | Map backend server name → gamemode (see below). |
| `security.*` | Rate limit per IP, optional IP whitelist (wildcards and CIDR), connection limits. `security.replay-protection.*` is read but currently **not applied** to incoming votes. |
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

## Vote queue

A plugin message can only be sent to a backend that has **at least one player online**. So that no vote is lost
when the target server is empty, the proxy keeps such votes in a queue and delivers them later:

- **When is a vote queued?** When the target backend has no player at that moment: the server of the voting
  player (briefly between two servers), every backend for an offline player (`method: all` or without
  `gamemodes`), or – with `gamemodes` – no configured backend has a player.
- **When is it delivered?** About 1.5 seconds after a player connects to the target server, and additionally
  every 10 seconds for all servers that now have players. Each vote is removed from the queue when it was
  sent, so it is delivered **once**. With `gamemodes` a queued vote goes to the **first configured server that
  gets a player** – exactly one backend, as before.
- **Limits:** `queue.max-per-server` (default 500, the oldest vote is dropped when full) and
  `queue.max-age-minutes` (default 1440 = 24 h, older votes are dropped). `queue.enabled: false` restores the
  old behaviour (votes for empty servers are dropped and logged).
- **Restart:** the queue is saved to `pending-votes.json` in the proxy plugin folder and loaded again on start.
- `/bvote status` shows how many votes are waiting. The proxy console logs queuing, delivery, overflow and expiry.

Remaining limits:

- The proxy sends the plugin message but cannot confirm that the backend processed it (plugin not installed,
  wrong channel/secret). Check the backend console in that case.
- If the whole network is empty, votes wait until the first player joins the target server (or expire).
- The proxy needs the player to be online on the network to send the vote to "the player's server"; otherwise the
  offline path above is used.

## Reload

`/bvote reload` re-reads the proxy config (`config.yml` / `config.properties`) and the language file:

| Applied immediately | Needs more |
|---|---|
| language and texts, `admin-players`, `notifications.join-notify`, `receiver.debug`, `forwarding.*` (method, secret, gamemodes, queue, channel) | **Receiver settings** (host, port, tokens, v1 protocol, `security.*`): the receiver is restarted automatically – votes arriving during the few seconds of restart are lost. It is only restarted when one of these settings really changed. |

- If the config file cannot be read, nothing changes and the old config stays active.
- If the restarted receiver cannot start with the new settings, the previous settings are restored and the
  command reports it. A port that is busy is only logged by the receiver (`auto-port-finder` picks a free one).
- If you change `forwarding.channel`, set the same channel on every backend (the reload reminds you).
- bStats and the plugin itself are not reloaded – use a restart to update the plugin jar.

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
