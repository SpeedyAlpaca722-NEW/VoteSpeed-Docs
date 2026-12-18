# Lucky Vote, Combo & Double Rewards

## Lucky Vote

Each vote has a chance to trigger extra rewards.

```yaml
# config.yml
lucky-vote:
  enabled: true
  chance: 5.0        # percent (0–100)
```

```yaml
# rewards.yml
lucky-vote:
  commands:
    - "give %player% diamond 5"
```

- Only for players who are **online** when the vote arrives.
- Commands run as plain console commands; placeholders `%player%`, `%totalVotes%`, `%streak%`, `%points%`.
  Reward prefixes such as `[money] 50` work here ([Reward prefixes](../configuration/rewards.md#reward-prefixes)).
- The player gets `lucky-vote-player`, everybody gets `lucky-vote-broadcast` (language file; empty = no broadcast).

## Vote Combo

More votes on the same day give a higher multiplier.

```yaml
# config.yml
vote-combo:
  enabled: true
  multipliers:
    3: 1.2     # from the 3rd vote of the day
    5: 1.5
    10: 2.0
```

The highest threshold that the player's **daily votes** have reached is used. When the multiplier is above 1.0 the
player gets the `vote-combo` message.

## Double Rewards

### Scheduled windows

```yaml
# config.yml
double-rewards:
  enabled: true
  schedules:
    weekend:
      days: ["SATURDAY", "SUNDAY"]
      start-time: "00:00"
      end-time: "23:59"
      multiplier: 2.0
```

A window is active on the listed days between `start-time` and `end-time` (inclusive, `timezone` from
`config.yml`). A window cannot span midnight – split it into two windows (e.g. 20:00–23:59 and 00:00–02:00 on
the next day).

### Manual events

```
/vote admin double on [minutes] [multiplier]   # default 60 minutes, multiplier 2.0
/vote admin double off
```

A manual event works even when `double-rewards.enabled` is `false` and has priority over scheduled windows.
It is kept in memory only, so a restart ends it.

## What the multipliers actually do

Combo and double multipliers are multiplied with each other and give **bonus vote points**:

```
bonus points = round(points.per-vote × (combo × double − 1))
```

Example: `per-vote: 2`, combo 1.5, double 2.0 → 2 × (3.0 − 1) = **4 bonus points** (on top of the normal points).

Reward commands from `rewards.yml` are **not** repeated or multiplied. If points are disabled the multipliers have
no effect.

## Placeholders

| Placeholder | Value |
|---|---|
| `%votespeed_double_active%` | `true` while a manual or scheduled double event runs |
| `%votespeed_multiplier%`, `%votespeed_double_multiplier%` | current double multiplier, e.g. `2.0x` |
| `%votespeed_combo_current%` | votes today |
| `%votespeed_combo_multiplier%` | current combo multiplier, e.g. `1.5x` |
