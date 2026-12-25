# Vote Claims & Gamemodes

By default a vote reward is paid out **instantly**. With the claim system, the reward is stored instead and the
player collects it with `/vote claim` or the **Claim button** in the Vote GUI. Every reward can be collected
**only once** and in **only one gamemode** - even when several servers share one database.

![The claim button in the Vote GUI](../assets/img/vote-gui-claim.jpg)

## Claim mode

```yaml
# config.yml
claims:
  mode: claim      # instant (default) = pay out immediately | claim = store, collect with /vote claim
```

| Mode | Behaviour |
|---|---|
| `instant` | Classic behaviour: rewards are paid out the moment the vote arrives. |
| `claim` | One claim is stored per vote. It contains all rewards of that vote (normal rules, first-vote bonus, lootbag item). |

Players get a short message when a reward is waiting, and again when they join. `/vote claim` (or the chest in the GUI)
pays out all open claims at once. `/vote next` shows the latest rewards and where each one was collected.

If a claim cannot be stored (for example the database is down), the reward is paid out instantly instead of being lost.
If a payout breaks halfway, the remaining commands are moved to the offline queue - commands that already ran never run twice.

![/vote claim pays out all stored rewards at once](../assets/img/vote-claim-chat.jpg)

## Gamemodes

A *gamemode* groups backend servers. Servers with the same gamemode count as **one** server, a different gamemode is a
separate game. A claim can be collected in exactly one gamemode.

```yaml
# config.yml of each backend server
server:
  gamemode: "citybuild"   # empty = "default"
  id: "citybuild-1"       # optional, shown in overviews (empty = same as gamemode)
```

Requirements for several servers:

- Use the **same MySQL database** on every backend (`storage.type: mysql`). With SQLite each server only sees its own claims.
- Set `claims.mode: claim` on every backend.

### Proxy (BungeeCord / Velocity)

The proxy needs to know which backend belongs to which gamemode. With gamemodes configured, a vote for an **offline** player
is processed by exactly **one** backend (otherwise every backend would count and reward it).

BungeeCord `config.yml`:

```yaml
forwarding:
  gamemodes:
    lobby-1: lobby
    lobby-2: lobby
    citybuild-1: citybuild
```

Velocity `config.properties`:

```properties
forwarding.gamemode.lobby-1=lobby
forwarding.gamemode.lobby-2=lobby
forwarding.gamemode.citybuild-1=citybuild
```

Use the server names exactly as in your proxy config. Without gamemodes the proxy behaves as before.

## Claim button in the Vote GUI

`gui.yml` (inside `vote-gui:`):

```yaml
claim-button:
  enabled: true
  slot: 24
  material: CHEST
  name: "&a&lClaim Rewards"
  lore:
    - "&7Open rewards: &e%open%"
    - "&7Gamemode: &f%gamemode%"
```

The button is shown when `claims.mode` is `claim`, or as long as rewards are still open. Bedrock players get the
button as the last entry of the vote form.

## Overviews

| Command | Who | Shows |
|---|---|---|
| `/vote next` | Player | Cooldown per site and the latest rewards (open, or collected in which gamemode/server) |
| `/vote admin overview <player>` | Admin | Per site whether the player voted today, plus the latest rewards |

## Testing without a second server

- `/vote admin simulate <player> <site>` simulates a vote in the game.
- To try the one-gamemode rule on a single server: set `server.gamemode`, vote, run `/vote admin reload`, change the gamemode and claim.

## Related

- Placeholder `%votespeed_pending_rewards%` counts queued offline commands (not claims).
- Crate keys, rewards and pouches that could not be delivered use a separate queue, collected with `/crate claim`
  (see [Crates](../crates/overview.md#claims)).
