# Top Voters & Resets

![Top voters](../assets/img/top-voters.png)

## Leaderboards

`/vote top <period> [page]` (permission `votespeed.top`) shows 10 players per page.

| Period | Based on |
|---|---|
| `daily` | votes today |
| `weekly` | votes this week (ISO week, Monday–Sunday) |
| `monthly` | votes this month |
| `lastmonth` | votes of the previous month (from the vote history) |
| `all` | total votes |

PlaceholderAPI: `%votespeed_top_<N>_name%` / `%votespeed_top_<N>_votes%` (all time) and
`%votespeed_top_<daily|weekly|monthly>_<N>_name|votes%`, N = 1–10. Empty places show `---` / `0`.

## Daily, weekly and monthly resets

Every `reset.check-interval-minutes` (default 5) VoteSpeed checks the date in the configured `timezone`:

| Reset | Happens when |
|---|---|
| daily | the date changed (midnight) |
| weekly | a new ISO week started |
| monthly | a new month started |

The last reset dates are stored in the database, so a restart does not reset twice and a reset that was missed
while the server was offline is done at the next check. On the very first start VoteSpeed only records today's date.

> `reset.daily-reset-time` exists in `config.yml` but is **not used** – resets always happen at midnight of the
> configured timezone. See [Known Limitations](../support/known-limitations.md).

## Automatic top-voter rewards

Before each reset the best players of the ending period can be rewarded.

```yaml
# config.yml
top-voter-rewards:
  enabled: true
```

```yaml
# rewards.yml
top-voter-rewards:
  daily:
    - place: 1
      commands:
        - "give %player% diamond 3"
  weekly:
    - place: 1
      commands:
        - "eco give %player% 5000"
    - place: 2
      commands:
        - "eco give %player% 2500"
  monthly:
    - place: 1
      commands:
        - "lp user %player% parent addtemp vip 30d"
```

Placeholders: `%player%`, `%place%`, `%votes%`, `%period%` (`daily`, `weekly`, `monthly`).

Important:

- Commands run as console commands even if the winner is offline. Use commands that work for offline players
  (permission/economy commands) or commands of plugins that queue items.
- Reward prefixes such as `[money] 500` work here ([Reward prefixes](../configuration/rewards.md#reward-prefixes)).
  The player's UUID is looked up by name; if it cannot be found, the line is run as a plain console command.
- If several servers share one MySQL database, enable `top-voter-rewards` on **one** server only.
