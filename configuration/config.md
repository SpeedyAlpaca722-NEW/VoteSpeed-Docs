# config.yml

The main configuration. `/vote admin reload` re-reads it. Things that are set up once at server start – the
receiver, storage, cache, hooks, forwarding and the timers (reset check, periodic reminder, update check) – only
change after a **restart**.

## Language

```yaml
language: en   # en or de – language of messages, GUIs and console output
```

## Receiver (Votifier)

```yaml
receiver:
  host: "0.0.0.0"          # address to listen on
  port: 8192               # vote sites connect here; a negative value disables the receiver
  auto-port-finder: true   # if the port is taken, try the next 9 ports
  disable-v1-protocol: false
  debug: false             # log every connection/vote in detail
  tokens:
    default: "CHANGE_ME"   # v2 token; CHANGE_ME or empty → a random token is generated and saved
```

- **v2 (NuVotifier tokens):** the vote site needs the token from `tokens.default`. You can add a separate token
  per site (`tokens.<serviceName>: "…"`); a vote whose service name matches uses that token, all others use
  `default`.
- **v1 (RSA):** the vote site needs the public key from `plugins/VoteSpeed/rsa/public.key`. Set
  `disable-v1-protocol: true` if no site uses v1.
- Built-in protection on backends (fixed): 20 votes/minute per IP with a burst of 5, replay protection
  (60 s), max. 50 connections, 10 s timeout. On proxies these values are configurable
  ([Proxy Setup](../advanced/proxy-setup.md)).
- On a backend behind a proxy that forwards votes, disable the receiver: `port: -1` and `auto-port-finder: false`.

> Never share tokens or the `rsa/` folder.

## Storage

```yaml
storage:
  type: sqlite             # sqlite or mysql
  sqlite:
    file: "votes.db"
  mysql:
    host: "localhost"
    port: 3306
    database: "votespeed"
    username: "root"
    password: ""
```

See [Database](../advanced/database.md). If the database cannot be opened, VoteSpeed disables itself.

## Votes

```yaml
anti-duplicate:
  enabled: true
  ignore-seconds: 300      # same player + same site within 300 s = ignored
require-online: false      # true = votes of offline players are ignored completely
vote-command:
  open-gui: true           # /vote opens the GUI (false = links in chat)
```

## Time

```yaml
timezone: "Europe/Berlin"          # IANA id; used for streaks, resets and all displayed times
date-format: "dd.MM.yyyy HH:mm"    # Java DateTimeFormatter pattern for displayed dates
reset:
  daily-reset-time: "00:00"        # not used – resets happen at midnight in `timezone`
  check-interval-minutes: 5        # how often VoteSpeed checks for a new day/week/month
```

Weeks start on Monday.

## Performance

```yaml
performance:
  async-vote-processing: true   # database work off the main thread; rewards still on the main thread
cache:
  enabled: true
  expiry-seconds: 60            # player data cache
```

## Update checker

```yaml
update-checker:
  enabled: true
  github-repo: "SpeedyAlpaca722-NEW/VoteSpeed"
```

Checks GitHub releases at startup and tells players with `votespeed.admin` on join when a newer version exists.

## Points and VoteParty

```yaml
points:
  enabled: true
  per-vote: 1
  per-streak-bonus: 0
voteparty:
  enabled: true
  votes-needed: 50
  reset-after-party: true
```

See [Vote Points & Shop](../features/vote-points-and-shop.md) and [VoteParty](../features/voteparty.md).

## Effects

```yaml
effects:
  broadcast: { enabled: true }
  actionbar: { enabled: true, message: "…" }
  title: { enabled: true, title: "…", subtitle: "…", fade-in: 10, stay: 40, fade-out: 10 }
  sound: { enabled: true, name: "ENTITY_PLAYER_LEVELUP", volume: 1.0, pitch: 1.0 }
```

**Currently not functional** – none of these settings is applied. See
[Reminders & Broadcasts](../features/vote-reminders.md#title-action-bar-and-sound-effects) for alternatives.

## Reminders and Discord

```yaml
reminder:
  enabled: true
  login-reminder: true
  periodic: { enabled: false, interval-minutes: 60 }
discord:
  enabled: false
  webhook-url: "https://discord.com/api/webhooks/YOUR_WEBHOOK_URL"
  embed-color: "#FFD700"
  message: "%player% voted on %service%! (Total: %totalVotes%)"
```

See [Reminders & Broadcasts](../features/vote-reminders.md) and [Discord Notifications](../features/discord-webhook.md).

## Hooks

```yaml
hooks:
  economy: { enabled: true, provider: auto }   # auto, vault, vaultunlocked
  luckperms: { enabled: true }
  tokenmanager: { enabled: true }
  crazycrates: { enabled: true }
  phoenixcrates: { enabled: true }
  itemsadder: { enabled: true }
  oraxen: { enabled: true }
  nexo: { enabled: true }
  discordsrv: { enabled: true }
```

A hook is only active if it is enabled **and** the plugin is installed. Optional DiscordSRV settings:
`hooks.discordsrv.channel` (default `vote-notifications`) and `hooks.discordsrv.message-template`. See
[Integrations](../integrations/placeholderapi.md).

## Bedrock

```yaml
bedrock-forms:
  enabled: true
  shop-confirm-dialog: true
```

See [Bedrock Support](../advanced/bedrock-support.md).

## Bonus events

```yaml
lucky-vote: { enabled: false, chance: 5.0 }
vote-combo:
  enabled: false
  multipliers: { 3: 1.2, 5: 1.5, 10: 2.0 }
double-rewards:
  enabled: false
  schedules:
    weekend: { days: ["SATURDAY", "SUNDAY"], start-time: "00:00", end-time: "23:59", multiplier: 2.0 }
```

See [Lucky Vote, Combo & Double Rewards](../features/bonus-events.md).

## Milestones and top voters

```yaml
milestones:
  enabled: true
top-voter-rewards:
  enabled: false
```

See [Milestones](../features/milestones.md) and [Top Voters](../features/top-voters.md).

## Network: gamemode, claims, forwarding

```yaml
server:
  gamemode: ""     # gamemode of this server; empty = "default"
  id: ""           # display name of this server; empty = gamemode
claims:
  mode: instant    # instant or claim
forwarding:
  method: none     # none or pluginMessaging
  pluginMessaging:
    channel: "votespeed:vote"
    secret: ""     # must equal forwarding.secret on the proxy
```

See [Vote Claims](../features/vote-claims.md) and [Proxy Setup](../advanced/proxy-setup.md).
