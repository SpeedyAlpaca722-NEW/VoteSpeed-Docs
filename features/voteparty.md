# VoteParty

A VoteParty is a server-wide goal: every vote (from any player) increases one global counter. When the counter
reaches the goal, all online players get the VoteParty rewards.

![/vote party at 49 of 50, then the vote that starts the party](../assets/img/voteparty.jpg)

## Configuration

```yaml
# config.yml
voteparty:
  enabled: true
  votes-needed: 50
  reset-after-party: true
```

| Option | Meaning |
|---|---|
| `enabled` | Turn the counter on/off |
| `votes-needed` | Votes needed for one party |
| `reset-after-party` | `true`: counter goes back to 0 after each party. `false`: the counter keeps counting and a party starts at every multiple of `votes-needed` (50, 100, 150, …) |

The counter is stored in the database, so it survives restarts and is shared by all servers using the same MySQL.

## Rewards

```yaml
# rewards.yml
voteparty-rewards:
  commands:
    - "give %player% diamond 3"
    - "eco give %player% 500"
  player-message: "&d&lVoteParty! &7Thanks to everyone who voted!"
```

When the goal is reached:

1. All online players see the `vote-party-broadcast` message (language file, placeholders `%current%`, `%needed%`).
2. For **every online player** the `commands` run as console commands (`%player%`, `%uuid%`, `%current%`, `%needed%`)
   and the `player-message` is sent.

> **PinataParty takes over:** if `pinata.yml` has `enabled: true`, a VoteParty starts a **pinata countdown instead of**
> the `voteparty-rewards` (the broadcast is still sent). See [PinataParty](../pinata/overview.md).

Reward prefixes such as `[money]` work in VoteParty commands ([Reward prefixes](../configuration/rewards.md#reward-prefixes)).

## Commands and placeholders

| | |
|---|---|
| `/vote party` (`votespeed.party`) | Current progress |
| `%votespeed_party_current%`, `%votespeed_party_needed%`, `%votespeed_party_remaining%` | Counter values |
| `%votespeed_party_progress%` | Percentage, e.g. `64%` |
| `%votespeed_party_progressbar%` | Text progress bar |
| `%votespeed_party_active%` | `true` while the counter is at/over the goal |
