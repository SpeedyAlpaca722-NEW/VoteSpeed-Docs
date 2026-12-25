# Daily Lootbag & First-Vote Bonus

## Daily Lootbag

Every vote draws **one item** from a list that the player has **not received yet today**. The day changes at midnight in
the configured `timezone` (`config.yml`). With a shared database this works across servers as well.

![The lootbag preview in the Vote GUI](../assets/img/vote-gui-lootbag.jpg)

```yaml
# rewards.yml
lootbag:
  enabled: true
  daily-items: all                     # all (default) | a number like 4 | a range like 2-5
  same-for-all-players: false          # false (default) = own selection per player
  items:
    - id: iron
      weight: 50                       # relative chance
      display: "&f8 Iron Ingots"       # name in the GUI preview (optional)
      commands:
        - "give %player% iron_ingot 8"
      message: "&7Lootbag: &f8 Iron Ingots"
    - id: diamond
      weight: 10
      display: "&b2 Diamonds"
      commands:
        - "give %player% diamond 2"
```

- `id` must be unique; each id drops at most once per player and day.
- When every item was drawn, further votes that day draw nothing and the player gets a short message.
- Commands support the same prefixes as normal rewards (`[money]`, `[crate]`, `[luckperms]`, ...).
- With `claims.mode: claim` the lootbag item is part of the claim and is collected with it.

### Daily selection

By default every item of the list is available every day. With `daily-items` you pick **how many** items are
available per day; they are chosen at random from the list:

| `daily-items` | Result |
|---|---|
| `all` (default) | every item, every day |
| `4` | exactly 4 items per day |
| `2-5` | a random number between 2 and 5 per day |

- **Never the same two days in a row:** the selection of a day is never identical to the one of the day before
  (for example Monday diamond + iron, Tuesday not exactly diamond + iron again).
- `same-for-all-players: false` (default): every player gets their own selection each day.
  `true`: all players have the same selection on the same day.
- The selection needs no database entry: it is calculated from the date (and the player), so it is identical on all
  servers that use the same `rewards.yml`. Changing `daily-items` or the item list changes the selection of the
  current day.
- The number is capped by the number of items; if it is as large as the list, every item is available.
- Votes still draw one of today's available items that the player has not received yet; the weights apply to this
  selection. The GUI preview only lists today's selection.

### GUI preview

The Vote GUI shows an ender chest (`lootbag-button` in `gui.yml`, default slot 20) listing every item of today's selection:
`○` still possible, `✔` already drawn today. The last line says whether the rewards are **ready to claim**
or **already collected**. The button only appears when the lootbag is enabled.

## First-vote bonus

Add `first-vote-of-day: true` to the `condition` of a reward rule to pay it only for the **first vote of the day** (any site):

```yaml
# rewards.yml
rewards:
  first-vote-of-day:
    condition:
      first-vote-of-day: true
    commands:
      - "give %player% golden_apple 1"
    player-message: "&6Daily bonus! &eGolden Apple for your first vote today!"
```

It can be combined with the other conditions (`service`, `min-streak`, `total-votes-multiple`).

### Different bonus per weekday

By default the bonus is the same every day. With a `weekly` section a rule can pay something different on each weekday;
on Monday the week starts again, so every week looks the same:

```yaml
# rewards.yml
rewards:
  first-vote-of-day:
    condition:
      first-vote-of-day: true
    commands:                         # used when weekly is off, and for weekdays that are not listed
      - "give %player% golden_apple 1"
    weekly:
      enabled: true                   # false (default) = the commands above every day
      monday:
        commands: ["give %player% diamond 1"]
        player-message: "&6Monday bonus! &b1 Diamond"
      tuesday:
        commands: ["give %player% iron_ingot 8"]
      wednesday:
        commands: ["give %player% emerald 2"]
      thursday:
        commands: ["give %player% coal 16"]
      friday:
        commands: ["give %player% redstone 16"]
      saturday:
        commands: ["[money] 250"]
      sunday:
        commands: ["give %player% gold_block 1"]
```

- Keys are the English weekday names `monday` ... `sunday`. Each day takes `commands`, `player-message` and
  `broadcast-message`; a missing message falls back to the one of the rule.
- The weekday is taken in the configured `timezone` (`config.yml`), like the lootbag day.
- `weekly` works in every reward rule, not only in the first-vote bonus.
