# Pinata Rewards

Pinata rewards are lists of entries under `rewards:` in `pinata.yml`. Every command runs as a **console command**,
or – as in the vote rewards – with a reward prefix: `[money] 100`, `[luckperms] group vip 7d`, `[tokens] 5`,
`[crate] <name> <amount>`, `[phoenixcrate] <id> <amount>` (see [Rewards](../configuration/rewards.md)). Prefixes need a
player, so they work in per-player entries but not in `once` entries (those run as plain console commands). The same
applies to the commands of the `pinata-streak` milestones.

```yaml
rewards:
  hit:
    - chance: 50.0
      stop: true
      commands:
        - "give %player% leather 1"
    - chance: 25.0
      commands:
        - "give %player% iron_ingot 1"
  die:
    - chance: 100.0
      once: true
      commands:
        - "tellraw @a {\"text\":\"The piñata was destroyed!\",\"color\":\"light_purple\"}"
    - chance: 100.0
      commands:
        - "give %player% diamond 12"
```

## Sections

| Section | When | For whom |
|---|---|---|
| `countdown-start` | the spawn countdown starts | every online player |
| `countdown-end` | the countdown ends | every online player |
| `votes-reached` | the pinata vote counter / VoteParty goal is reached | every online player |
| `spawn` | a piñata spawned | every online player |
| `hit` | a player hits the piñata | the hitter |
| `last-hit` | the final hit | the last hitter |
| `die` | the piñata is destroyed | every player who hit it |
| `player-vote` | a player votes (every vote, while `pinata.yml` is enabled) | the voter |

## Entry options

| Option | Default | Meaning |
|---|---|---|
| `chance` | `100` | Chance in percent (0–100) |
| `commands` | – | Console commands |
| `permission` | – | Only players with this permission |
| `random-line` | `false` | Run only one random command of the list |
| `stop` | `false` | If this entry ran, skip the rest of the section (for this player) |
| `once` | `false` | Run only **once per piñata/event**, not once per player. Use it for broadcasts. `%player%` is not replaced in `once` entries. |
| `ignore-vanish` | `false` | Also give it to vanished players (they are skipped by default) |

Entries are processed from top to bottom. Combine `chance` and `stop` for "one of these" rewards: in the example
above a hit gives leather with 50 % – only if that fails, iron has a 25 % chance.

## Placeholders

| Placeholder | Meaning |
|---|---|
| `%player%`, `%hitter%` | player name (not in `once` entries) |
| `%uuid%` | player UUID (not in `once` entries) |
| `%health%` / `%maxHealth%` | remaining / maximum hits |
| `%contributors%` | number of players who hit it |
| `%rarity%` / `%type%` | rarity and mob type |
| `%totalVotes%`, `%streak%` | in `player-vote` only |

## Other reward sources

- Streak milestones: `pinata-streak.milestones` ([Configuration](configuration.md#piñata-streak)).
- `voteparty-rewards` in `rewards.yml` are **not** paid while `pinata.yml` is enabled – the VoteParty spawns a
  piñata instead.
