# Custom Items (ItemsAdder, Oraxen, Nexo)

GUI items in `gui.yml` and `shop.yml` can be custom items from resource-pack plugins.

| Plugin | Format | Hook |
|---|---|---|
| [ItemsAdder](https://www.spigotmc.org/resources/itemsadder.73355/) | `itemsadder:<namespace:id>` | `hooks.itemsadder.enabled` |
| [Oraxen](https://www.spigotmc.org/resources/oraxen.72448/) | `oraxen:<id>` | `hooks.oraxen.enabled` |
| [Nexo](https://www.spigotmc.org/resources/nexo.94901/) | `nexo:<id>` | `hooks.nexo.enabled` |

## Where it works

| File | Fields |
|---|---|
| `gui.yml` | `fill-empty`, `site-template`, `site-overrides.<site>`, `info-item`, `vote-next-button`, `lootbag-button`, `claim-button` |
| `shop.yml` | `shop-items.<id>.custom-item`, `fill-empty` |

`crates.yml` (all crate GUIs, see [Crate GUIs](../crates/gui-config.md)) works the same way. `milestones.yml` also contains `custom-item` fields, but they are **not applied** there.

```yaml
# gui.yml
vote-gui:
  site-overrides:
    TopG:
      custom-item: "oraxen:vote_emerald"

# shop.yml
shop-items:
  custom-sword:
    slot: 16
    material: DIAMOND_SWORD                 # fallback
    custom-item: "nexo:custom_diamond_sword"
    name: "&cCustom Sword"
    price: 50
    commands:
      - "nexo give %player% custom_diamond_sword 1"
```

- If the plugin is not installed, its hook is disabled or the id does not exist, `material` is used.
- The custom item is only the **icon**. What the player receives is decided by `commands`.

## Custom model data

For a vanilla resource pack, set `custom-model-data: <number>` together with `material`. This works in `gui.yml`,
`shop.yml` and `milestones.yml`. Crate reward and key items use `model-data` ([Rewards](../crates/rewards.md)).

## Crates

Crates can be shown as ItemsAdder or Nexo custom blocks or ModelEngine/BetterModel models with the crate option
`engine` ([Crate Files](../crates/crate-files.md#appearance-engine)). Reward items with all their components (incl.
custom items) can be added in the [editor](../crates/editor.md) by putting the real item into the reward slot.
