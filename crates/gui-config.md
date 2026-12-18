# Crate GUIs – `crates.yml`

`crates.yml` controls the master switch and the look of all player crate GUIs. Rewards, keys and rarities are
configured elsewhere ([Crate Files](crate-files.md), [Keys](keys.md), [Rewards](rewards.md)).

> `crates.yml` is read at server start only. Restart the server after changing it.

```yaml
enabled: true   # master switch for the built-in crate system (external crate plugins are not affected)
```

## Common options (every GUI)

```yaml
list-gui:
  title: ""                 # empty = text from the language file; & colour codes
  size: 54                  # 9, 18, 27, 36, 45 or 54
  fill-empty:
    enabled: true
    material: GRAY_STAINED_GLASS_PANE
    name: " "
    custom-model-data: 0    # no effect in crates.yml
    custom-item: ""         # no effect in crates.yml
  close-button:             # always at slot size − 5
    material: BARRIER
```

> The `custom-model-data` and `custom-item` fields in `crates.yml` are read but **not applied** – the crate GUIs
> use plain materials.

## The GUIs

| Section | Opened by | Extra options |
|---|---|---|
| `list-gui` | `/crate`, `/crate list` | – |
| `keys-gui` | `/crate keys` | – |
| `claim-gui` | `/crate claim` | `claim-all-button` (at `size − 3`) |
| `preview-gui` | preview click, `/crate preview <id>` | title supports `%crate%` |
| `reroll-gui` | after an opening with rerolls | `reward-slot` 13, `claim-slot` 11, `reroll-slot` 15, `claim-button`, `reroll-button` (`material`, `exhausted-material` when no rerolls are left) – no close button |
| `mass-open-gui` | opening a crate with `mass-open.enabled` | `key-info` (`slot` 4), `tier-start-slot` 10 (tiers are placed left to right), `tier-button` (`material`, `locked-material` when the player cannot use the tier) |
| `selective-gui` | – | **no effect** – the selective GUI does not read this section |

The history and winners GUIs are configured in `crate-history.yml` and `crate-winners.yml`
([History & Winners](history-and-winners.md)). Texts (names, lore) of all buttons are in the language files.
