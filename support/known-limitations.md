# Known Limitations

This page lists options that exist in the default files but currently have **no effect**, default values that do
not work as the comments suggest, and other limits of the current version. Everything else in this documentation
describes working behaviour.

## Options without effect

| File | Option | Note |
|---|---|---|
| `config.yml` | whole `effects` section (sounds, titles, particles, fireworks, `effects.broadcast.enabled`) | Not used. Use `title`/`playsound` commands in `rewards.yml` ([Reminders & Broadcasts](../features/vote-reminders.md)). |
| `config.yml` | `reset.daily-reset-time` | Not used; daily resets happen at midnight of `timezone`. |
| `crates.yml` | `custom-model-data`, `custom-item` in GUI sections; the whole `selective-gui` section | Read but not applied. |
| `milestones.yml` | `custom-item` | Read but not applied (`custom-model-data` works). |
| crate files | `simultaneous-openings`, `portable`, `keys.accepts-virtual`, `keys.cant-drop`, `keys.starting-amount`, `show-guaranteed-in-animation`, `animation-visibility`, `proximity-distance`, `hologram.range`, `hologram.update-interval`, `hologram.background-color`, `menus.*`, `model-engine.block-id`, `better-model.block-id`, `nexo.model-id`, `itemsadder.model-id` | See [Crate Files](../crates/crate-files.md). |
| crate rewards | `share-with-online`, reward-level `firework` | See [Crate Rewards](../crates/rewards.md). |
| crate particle phases | `settings` | Not evaluated ([Animations](../crates/animations.md)). |
| key files | `priority`, `rarity` | See [Keys](../crates/keys.md). |
| `pinata.yml` | `mob.entity-type`, `mob.name-visible` and the sections `world-whitelist`, `hologram`, `damage-numbers`, `pig-hunt`, `party-mode`, `shop`, `leaderboard` | Use `advanced.entity-type` for the mob type ([Piñata Configuration](../pinata/configuration.md)). |
| `plugin.yml` | permission `votespeed.crate` | Declared, never checked. |
| `config.yml` | `hooks.advancedcore.*` (not in the default file) | AdvancedCore is detected, but nothing uses the hook. |

## Behaviour to know

- **Reward prefixes** (`[money]`, `[luckperms]`, `[tokens]`, `[crate]`, `[phoenixcrate]`) work in all vote reward
  sections, but not in PinataParty rewards and crate reward commands.
- **Shop `money-price`** is ignored silently when no economy plugin is available – the item then costs only points.
- **LuckPerms durations** support `s`, `m`, `h`, `d` and plain hours; anything else (e.g. `1w`) becomes 24 hours.
- **Proxy `/bvote reload`** does not reload; restart the proxy after changes.
- **Plugin messaging** delivers forwarded votes only to backends with at least one player online.
- **Top-voter reset** in a network with a shared database is not coordinated between servers – enable
  `top-voter-rewards` on one server only.
- **Player cache** with several servers on one MySQL can write back older values ([Database](../advanced/database.md#cache)).
- **Bedrock forms** need the Floodgate API; with only Geyser on the server, forms are detected but cannot be sent
  ([Bedrock](../advanced/bedrock-support.md#troubleshooting)).
- **Folia:** the piñata glow colour is not applied, because Folia has no scoreboard teams. The piñata still glows.
- **Developer events:** cancelling `PinataSpawnEvent` has no effect ([Developer API](../advanced/developer-api.md)).
- **Manual double-rewards events** (`/vote admin double on`) end on a restart.
- **`/vote admin reset all`** has no confirmation.
