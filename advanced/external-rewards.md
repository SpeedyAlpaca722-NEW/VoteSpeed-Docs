# External Reward Files

You can split reward rules into several files.

```yaml
# rewards.yml
external-reward-files: true   # default true
```

VoteSpeed then loads every `.yml` file in `plugins/VoteSpeed/rewards/` (the folder is created automatically).
Each file needs a `rewards:` section in exactly the same format as in `rewards.yml`:

```yaml
# plugins/VoteSpeed/rewards/streaks.yml
rewards:
  streak-3day:
    condition:
      min-streak: 3
    commands:
      - "give %player% golden_apple 3"
    player-message: "&63-day streak! &e3 Golden Apples!"
    chance: 100

  streak-7day:
    condition:
      min-streak: 7
    commands:
      - "[luckperms] group vip 24h"
    player-message: "&6&l7-day streak! &eVIP for 24h!"
    chance: 100
```

- The rules are added to the rules from `rewards.yml`; all of them are checked on every vote
  ([rewards.yml](../configuration/rewards.md)).
- Only reward rules are read from external files – `lootbag`, `milestones`, `voteparty-rewards` etc. stay in
  `rewards.yml`.
- The order in which files are loaded is not guaranteed. Do not rely on it.
- Do not name a rule `default` in an external file – use it only once, in `rewards.yml`.
- Apply changes with `/vote admin reload`. The console shows one line per loaded file.
