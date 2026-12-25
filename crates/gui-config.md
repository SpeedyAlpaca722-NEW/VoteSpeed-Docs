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
    custom-model-data: 0    # > 0 sets the custom model data of this item
    custom-item: ""         # itemsadder:<namespace:id> | oraxen:<id> | nexo:<id>
  close-button:             # always at slot size − 5
    material: BARRIER
```

> `custom-item` replaces the `material` of that item with the item of the custom-item plugin (the name and lore from
> the language files stay). It needs the matching plugin and the `hooks` switch in `config.yml`; if the plugin or the
> item is missing, the plain `material` is used. `custom-model-data` is applied afterwards. For the `reroll-button`
> and the `tier-button` both fields only apply while the button is usable (not for `exhausted-material` /
> `locked-material`).

## The GUIs

![The crate list (/crate)](../assets/img/crate-list.jpg)

| Section | Opened by | Extra options |
|---|---|---|
| `list-gui` | `/crate`, `/crate list` | – |
| `keys-gui` | `/crate keys` | – |
| `claim-gui` | `/crate claim` | `claim-all-button` (at `size − 3`) |
| `preview-gui` | preview click, `/crate preview <id>` | title supports `%crate%` |
| `reroll-gui` | after an opening with rerolls | `reward-slot` 13, `claim-slot` 11, `reroll-slot` 15, `claim-button`, `reroll-button` (`material`, `exhausted-material` when no rerolls are left) – no close button |
| `mass-open-gui` | opening a crate with `mass-open.enabled` | `key-info` (`slot` 4), `tier-start-slot` 10 (tiers are placed left to right), `tier-button` (`material`, `locked-material` when the player cannot use the tier) |
| `selective-gui` | selecting a reward of a `SELECTIVE` crate | `title` (supports `%crate%`), `fill-empty`, `close-button` (slot 49). The size is fixed at 54 slots (reward grid and page buttons) – there is no `size` option |

The history and winners GUIs are configured in `crate-history.yml` and `crate-winners.yml`
([History & Winners](history-and-winners.md)). Texts (names, lore) of all buttons are in the language files.
