# Vote Points & Shop

![The vote shop](../assets/img/shop-gui.png)

## Vote points

Every vote gives points when `points.enabled` is `true`:

```yaml
# config.yml
points:
  enabled: true
  per-vote: 1           # points per vote
  per-streak-bonus: 0   # extra points per streak day
```

Points per vote = `per-vote + per-streak-bonus × (streak − 1)`.
Example: `per-vote: 1`, `per-streak-bonus: 1`, streak 5 → 1 + 1 × 4 = **5 points**.

Vote combo and double rewards add **bonus points** on top (see [Bonus Events](bonus-events.md)).

| Command | Permission | |
|---|---|---|
| `/vote points` | `votespeed.points` | Show your points |
| `/vote admin points <set\|add\|remove> <player> <amount>` | `votespeed.admin` | Change points |

Placeholders: `%votespeed_points%`, `%votespeed_shop_balance%`, `%votespeed_points_rank%`.

## Vote shop

`/vote shop` (permission `votespeed.shop`) opens a chest GUI where players spend points. Bedrock players get a
native form with an optional confirmation dialog. The shop is configured in [`shop.yml`](../configuration/shop.md).

```yaml
shop-items:
  money-boost:
    slot: 14
    material: GOLD_INGOT
    name: "&6Money Boost"
    lore:
      - "&8Price: &6%price% Points &7+ &6500$"
      - "&8Your balance: &6%points%"
    price: 10            # vote points
    money-price: 500.0   # optional, needs Vault/VaultUnlocked
    commands:
      - "eco give %player% 1000"
```

How a purchase works:

1. If `money-price` > 0, an economy must be available and the player must have that much money.
2. `price` points are taken.
3. The money is withdrawn (if this fails, the points are given back).
4. `commands` run as console commands (`%player%`, `%uuid%`).

Notes:

- Without an economy plugin items with a `money-price` cannot be bought (message `vote-shop-no-economy`, no points are spent; the console warns at startup).
- Shop commands are console commands; reward prefixes such as `[money]` and `[luckperms]` work here ([Reward prefixes](../configuration/rewards.md#reward-prefixes)).
- `enabled: false` in `shop.yml` blocks `/vote shop` and hides it from tab completion.
