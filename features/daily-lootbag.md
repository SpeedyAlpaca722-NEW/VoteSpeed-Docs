# Daily Lootbag & First-Vote Bonus

## Daily Lootbag

Every vote draws **one item** from a list that the player has **not received yet today**. The day changes at midnight in
the configured `timezone` (`config.yml`). With a shared database this works across servers as well.

```yaml
# rewards.yml
lootbag:
  enabled: true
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

### GUI preview

The Vote GUI shows an ender chest (`lootbag-button` in `gui.yml`, default slot 20) listing every item:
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
