# Configuration Files – Overview

All files are in `plugins/VoteSpeed/` and are created on the first start. `config.yml`, `sites.yml`, `rewards.yml`, `gui.yml`, `shop.yml`,
`milestones.yml`, `pinata.yml`, `crates.yml`, `crate-history.yml` and `crate-winners.yml` contain English and German
comments; the crate files written by the plugin (`crates/*.yml`, `crate-keys.yml`, `crate-rarities.yml`,
`crate-pouches.yml`) have none.

| File | Purpose | Reload |
|---|---|---|
| [`config.yml`](config.md) | receiver, database, features, hooks, network | `/vote admin reload` (some parts need a restart) |
| [`sites.yml`](sites.md) | vote sites, links, cooldowns | `/vote admin reload` |
| [`rewards.yml`](rewards.md) | vote rewards, lootbag, VoteParty, lucky vote, milestones, top voters | `/vote admin reload` |
| `rewards/*.yml` | [external reward files](../advanced/external-rewards.md) | `/vote admin reload` |
| [`gui.yml`](gui.md) | `/vote` GUI | `/vote admin reload` |
| [`shop.yml`](shop.md) | vote shop | `/vote admin reload` |
| [`milestones.yml`](milestones.md) | milestones GUI | `/vote admin reload` |
| [`lang/en.yml`, `lang/de.yml`](language.md) | all texts | `/vote admin reload` |
| [`pinata.yml`](../pinata/configuration.md) | PinataParty | `/vote admin pinata reload` |
| [`crates.yml`](../crates/gui-config.md) | crate GUIs and master switch | restart |
| [`crates/<id>.yml`](../crates/crate-files.md) | one file per crate | `/crate admin reload` |
| [`crate-keys.yml`](../crates/keys.md) | keys | `/crate admin reload` |
| [`crate-rarities.yml`](../crates/rewards.md#rarities) | rarities | `/crate admin reload` |
| [`crate-pouches.yml`](../crates/pouches.md) | pouches | `/crate admin reload` |
| `crate-locations.yml` | placed crates (written by the plugin) | – |
| [`crate-history.yml`](../crates/history-and-winners.md) | win history | `/crate admin reload` |
| [`crate-winners.yml`](../crates/history-and-winners.md#winners-list-crate-winnersyml) | winners list, opening counter | `/crate admin reload` |
| `rsa/public.key`, `rsa/private.key` | Votifier v1 keys (generated) – keep private | – |
| `votes.db` | SQLite database (if `storage.type: sqlite`) | – |

## General tips

- YAML uses spaces, never tabs. Put texts with `&`, `#`, `:` or `%` in quotes.
- After a failed reload, check the console for the line that names the broken file.
- Colours: `&` codes, `&#RRGGBB` and MiniMessage tags work in all texts.
- `custom-item` (ItemsAdder/Oraxen/Nexo) works in `gui.yml` and `shop.yml`
  ([Custom Items](../integrations/custom-items.md)).
- Keep backups of `votes.db` (or your MySQL database) and of the `rsa/` folder.
