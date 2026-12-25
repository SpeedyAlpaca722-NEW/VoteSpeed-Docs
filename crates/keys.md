# Keys

Keys are defined in `plugins/VoteSpeed/crate-keys.yml`. On the first start the key `starter_key` is created.

![A key in /crate keys](../assets/img/crate-keys.jpg)

```yaml
keys:
  starter_key:
    display-name: '&d&lStarter Key'
    enabled: true
    virtual: true
    glowing: true
    linked-crates:
      - starter
    priority: 0
    item:
      material: TRIPWIRE_HOOK
      display-name: '&d&lStarter Key'
      lore:
        - '&7Use this to open a Starter Crate'
      model-data: 0
```

| Key | Default | Meaning |
|---|---|---|
| `display-name` | `&dCrate Key` | Name in messages and GUIs |
| `enabled` | `true` | Disabled keys cannot be given and do not count |
| `virtual` | `true` | `true` = stored in the database, `false` = physical item |
| `glowing` | `false` | Enchantment glint on the physical key item |
| `linked-crates` | `[]` | Crates this key opens (in addition to the crate's own `linked-keys`) |
| `item` | – | Look of the key item: `material`, `display-name`, `lore`, `model-data`, `amount`, `enchants`, `flags`, `serialized-item` |
| `priority` | `0` | Sort order: keys with a lower value come first in `/crate keys`, in messages naming the keys of a crate and when keys are used up. Equal values are sorted by id |

## Linking keys and crates

A key opens a crate if the crate lists it in `linked-keys` **or** the key lists the crate in `linked-crates`.

If a crate has **several** linked keys, one opening needs **each** of them (in the quantity from the crate's
`linked-key-quantities`, default 1). The number of possible openings is the minimum over all linked keys.

## Virtual and physical keys

| | Virtual | Physical |
|---|---|---|
| Stored | database (per player) | as an item in the inventory |
| Offline delivery | works | goes to the crate claim queue |
| Full inventory | – | goes to the claim queue |
| Shown in `/crate keys` | yes | yes (type label) |
| Crate setting `keys.accepts-virtual: false` | not counted for that crate | – |
| Crate setting `keys.accepts-physical: false` | – | not counted for that crate |
| Crate setting `keys.cant-drop: true` | – | the item cannot be dropped |
| Crate setting `keys.starting-amount: N` | N of each linked key on the player's very first join | – |
| Crate setting `keys.must-hold-in-hand: true` | – | the key item must be in the main hand |

## Giving and taking keys

```
/crate admin key give <key> <player|all> [amount]
/crate admin key take <key> <player> [amount]
/crate admin key set  <key> <player> <amount>
```

- `all` gives the key to every player who is **online**.
- `take` and `set` change **virtual** keys only; physical key items stay untouched.

These commands also work from the console, so you can use them in vote rewards:

```yaml
# rewards.yml
rewards:
  default:
    commands:
      - "crate admin key give starter_key %player% 1"
```

## Placeholders

| Placeholder | Value |
|---|---|
| `%votespeed_crate_keys_<keyId>%` | virtual keys of this type |
| `%votespeed_crate_keys_total%` | all virtual keys |
