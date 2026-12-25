# Vote Streaks

A streak counts **consecutive calendar days** on which a player voted at least once. The day is determined in the
`timezone` from `config.yml`.

![Output of /vote stats with the current and the best streak](../assets/img/vote-stats.jpg)

| Situation at the time of a vote | Streak |
|---|---|
| First vote ever | 1 |
| Already voted today | unchanged (several votes per day count once) |
| Last vote was yesterday | +1 |
| Last vote was 2 or more days ago | back to 1 |

The best streak ever reached is stored separately. The streak is only recalculated when a vote arrives, so a player
who stopped voting keeps showing the old streak until their next vote.

## Where streaks are used

- **Points**: `points.per-streak-bonus` adds `bonus × (streak − 1)` points per vote ([Vote Points](vote-points-and-shop.md))
- **Reward conditions**: `condition.min-streak` in `rewards.yml` ([Rewards](../configuration/rewards.md))

```yaml
# rewards.yml
rewards:
  streak-7:
    condition:
      min-streak: 7
    commands:
      - "give %player% diamond 1"
    player-message: "&6Streak of %streak% days – bonus diamond!"
```

`min-streak: 7` pays on **every** vote while the streak is 7 or higher. To pay only once when a total is reached, use
[milestones](milestones.md) (they count total votes) instead.

## Commands and placeholders

| | |
|---|---|
| `/vote stats` | shows streak and best streak |
| `/vote admin streak <set\|add\|remove> <player> <amount>` | change a streak |
| `%votespeed_streak%`, `%votespeed_best_streak%` | PlaceholderAPI |
| `%streak%`, `%bestStreak%` | inside reward commands/messages |
