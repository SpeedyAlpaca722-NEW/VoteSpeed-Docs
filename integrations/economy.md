# Economy (Vault / VaultUnlocked)

VoteSpeed integrates with economy plugins through Vault v1 and VaultUnlocked v2 APIs, allowing you to give or require money as part of vote rewards and shop purchases.

## Supported Economy Plugins

Any economy plugin that registers an economy with Vault or VaultUnlocked works with VoteSpeed (for example EssentialsX).
VoteSpeed talks only to the Vault/VaultUnlocked API, never to an economy plugin directly.

## Configuration

```yaml
# config.yml
hooks:
  economy:
    enabled: true
    provider: auto
```

| Option | Description |
|---|---|
| `enabled` | Enable/disable economy integration |
| `provider` | `auto` = detect automatically (VaultUnlocked preferred), `vault` = force Vault v1, `vaultunlocked` = force VaultUnlocked v2 |

## Using Money in Rewards

Use the `[money]` command prefix to deposit money directly:

```yaml
# rewards.yml
rewards:
  default:
    commands:
      - "give %player% diamond 1"
      - "[money] 100"
    player-message: "&aYou received 1 Diamond + $100!"
    chance: 100
```

The `[money]` prefix uses the Vault/VaultUnlocked API directly — no need for the `eco give` command.

## Money Cost in Shop

Shop items can require money in addition to vote points:

```yaml
# shop.yml
shop-items:
  money-boost:
    slot: 14
    material: GOLD_INGOT
    name: "&6Money Boost"
    lore:
      - "&71000$ Ingame money"
      - "&7Price: &6%price% Points &7+ &6500$"
    price: 10
    money-price: 500.0
    commands:
      - "eco give %player% 1000"
```

The player must have both enough vote points and enough money. Without an economy plugin the item cannot be bought (nothing is charged; the console warns at startup).

## Where money is used

| Feature | How |
|---|---|
| Vote rewards | `[money] <amount>` in `rewards.yml` rules, external reward files, the lootbag and vote claims |
| Shop | `money-price` per item (in addition to points) |
| Crates and pouches | `open-money-cost` per opening (mass-open: fee × number of crates, charged once) |
| PinataParty | money pool (`/vote pool <amount>`) |
| Placeholder | `%votespeed_balance%` |

`[money]` works in all vote reward sections (rules, lootbag, claims, VoteParty, lucky vote, milestones, top voters,
shop). In PinataParty rewards and crate reward commands it does not – use e.g. `eco give %player% 500` there.

## Vault and VaultUnlocked

VoteSpeed supports Vault (API v1) and VaultUnlocked (API v2). With `provider: auto`, VaultUnlocked is preferred if
both are present.

## Troubleshooting

- **"Not enough money" but player has money:** Ensure your economy plugin is properly hooked into Vault. Check `/vault-info` or similar.
- **Economy not detected:** Make sure Vault (or VaultUnlocked) is installed AND an economy provider plugin (e.g., EssentialsX) is also installed. Vault alone is not an economy — it's a bridge.
