# rewards.yml

`rewards.yml` defines what a vote gives. Reload with `/vote admin reload`.

## Reward rules

```yaml
rewards:
  default:                       # always runs (with its chance)
    commands:
      - "give %player% diamond 1"
      - "[money] 100"
    player-message: "&aYou received &e1 Diamond &a+ &e100$&a!"
    broadcast-message: ""
    chance: 100

  topg-bonus:                    # only for votes from TopG
    condition:
      service: "TopG"
    commands:
      - "give %player% emerald 3"
    chance: 100
```

On every vote, VoteSpeed checks **every** rule from top to bottom (plus all rules from
[external files](../advanced/external-rewards.md)). Each rule whose conditions match and whose `chance` roll succeeds
runs. `default` runs last and has no conditions. Rules are not exclusive – a vote can trigger several rules.

| Option | Meaning |
|---|---|
| `commands` | Commands (console) – reward prefixes allowed ([below](#reward-prefixes)) |
| `player-message` | Message to the voter (with the plugin prefix) |
| `broadcast-message` | Message to everybody |
| `chance` | 0–100 percent, whole numbers (default 100) |
| `type` | `normal` (default) or `random-pool` |
| `pool` | for `random-pool`: list of `commands` + `weight`; exactly one entry is chosen by weight |
| `condition` | optional, all given conditions must match |

### Conditions

| Condition | Matches when |
|---|---|
| `service: "TopG"` | the vote came from this site (case-insensitive, after name normalisation) |
| `min-streak: 7` | the current streak is at least 7 days |
| `total-votes-multiple: 50` | total votes are a multiple of 50 (50, 100, 150 …) |
| `first-vote-of-day: true` | it is the player's first vote today |

### Random pool

```yaml
rewards:
  random-pool:
    type: random-pool
    pool:
      - commands: ["give %player% golden_apple 5"]
        weight: 50
      - commands: ["give %player% diamond 10"]
        weight: 30
      - commands: ["give %player% netherite_scrap 2"]
        weight: 20
    player-message: "&eYou received a random reward!"
    chance: 100
```

## Placeholders

`%player%`, `%uuid%`, `%service%`, `%streak%`, `%bestStreak%`, `%totalVotes%`, `%dayVotes%`, `%weekVotes%`,
`%monthVotes%`, `%points%`.

## Reward prefixes

| Prefix | Effect | Needs |
|---|---|---|
| `[money] <amount>` | deposit money | Vault/VaultUnlocked + economy |
| `[luckperms] group <group> [duration]` | add a group (temporary with duration) | LuckPerms |
| `[luckperms] permission <node> <duration>` | add a temporary permission | LuckPerms |
| `[tokens] <amount>` | `tokenmanager give <player> <amount>` | TokenManager |
| `[crate] <args>` | `crazycrates give virtual <player> <args>` (e.g. `[crate] vote 1`) | CrazyCrates |
| `[phoenixcrate] <id> [amount]` | `crates giveKey <id> <player> <amount>` | PhoenixCrates |

Durations: `30d`, `12h`, `45m`, `30s` or a plain number (= hours). An invalid duration becomes 24 h.

Prefixes work in all vote reward sections: reward rules, external reward files, the
[lootbag](../features/daily-lootbag.md), [vote claims](../features/vote-claims.md), `voteparty-rewards`,
`lucky-vote`, `milestones`, `top-voter-rewards`, shop items and the [PinataParty rewards](../pinata/rewards.md)
(per-player entries) and in [crate reward commands](../crates/rewards.md#win-commands).

## Offline players

If the voter is offline (and `require-online: false`):

- prefix commands run immediately (money, LuckPerms … work offline),
- normal commands are stored and run about one second after the next join,
- `player-message` and `broadcast-message` are not sent.

With `claims.mode: claim` all commands and messages of a vote are stored as one claim instead
([Vote Claims](../features/vote-claims.md)).

## Other sections in rewards.yml

| Section | Page |
|---|---|
| `external-reward-files` | [External Reward Files](../advanced/external-rewards.md) |
| `lootbag` | [Daily Lootbag](../features/daily-lootbag.md) |
| `voteparty-rewards` | [VoteParty](../features/voteparty.md) |
| `lucky-vote` | [Lucky Vote, Combo & Double Rewards](../features/bonus-events.md) |
| `milestones` | [Milestones](../features/milestones.md) |
| `top-voter-rewards` | [Top Voters](../features/top-voters.md) |
