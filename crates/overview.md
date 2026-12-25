# Crates – Overview

VoteSpeed contains a complete crate system. You do not need CrateReloaded, CrazyCrates or similar plugins
(if you prefer those, see [External Crate Plugins](../integrations/crate-plugins.md)).

![Opening a crate with the Five Reel Casino animation](../assets/img/crate-opening.jpg)

## Building blocks

| Part | What it is | Configured in |
|---|---|---|
| **Crate** | A block (or 3D model) in the world, opened with keys | `crates/<id>.yml` – [Crate Files](crate-files.md) |
| **Key** | Virtual (stored in the database) or physical (an item) | `crate-keys.yml` – [Keys](keys.md) |
| **Reward** | Items and/or actions with a chance and an optional rarity | inside the crate file – [Rewards](rewards.md) |
| **Rarity** | Name and colour for rewards, optional fixed chance | `crate-rarities.yml` – [Rewards](rewards.md#rarities) |
| **Pouch** | An item that is opened by right-clicking it, no key needed | `crate-pouches.yml` – [Pouches](pouches.md) |
| **GUIs** | Crate list, keys, claim, preview, reroll, mass-open, selective | `crates.yml` – [Crate GUIs](gui-config.md) |
| **History / winners** | Every win is recorded; optional player view and server-wide winners list | `crate-history.yml`, `crate-winners.yml` – [History & Winners](history-and-winners.md) |

Everything can also be created and changed in the **[in-game editor](editor.md)** (`/crate admin editor`).

## First crate in five steps

1. The example crate `starter` (file `crates/starter.yml`) and the key `starter_key` are created on the first start
   (or create your own with `/crate admin crate create <id>` or in the editor).
2. Look at a block within 5 blocks and run `/crate admin crate place starter` – the block becomes the crate
   (or use `/crate admin crate give starter` and place the item).
3. Give a key: `/crate admin key give starter_key <player> 1`.
4. Right-click the crate to open it, left-click to preview the rewards (configurable per crate).
5. Adjust rewards in the editor or in `crates/starter.yml`, then `/crate admin reload`.

## Giving keys as vote rewards

Use a normal console command in `rewards.yml`:

```yaml
rewards:
  default:
    commands:
      - "crate admin key give starter_key %player% 1"
```

Virtual keys are stored even if the player is offline. Physical keys that cannot be handed out (offline or full
inventory) go to the claim queue.

## Claims

Keys, rewards, pouches and crate items that cannot be delivered (offline player, full inventory, interrupted
animation) are stored as **crate claims**. They are redeemed automatically when the player joins, and players can
open `/crate claim` to collect them. `%votespeed_crate_pending%` shows the number of open claims.

## Master switch

`crates.yml` → `enabled: false` blocks all player crate commands and interactions. Admin commands keep working.
External crate plugins are not affected.

## Reloading

`/crate admin reload` reloads crate files, keys, rarities, pouches, locations, `crate-history.yml` and
`crate-winners.yml`. `/vote admin reload` does **not** reload crates.

`crates.yml` (GUI appearance and the master switch) is only read when the server starts – restart after changing it.
