# Crate Commands

Main command `/crate`, alias `/crates`.

## Player commands

![Output of /crate help, with the history and the winners list turned on](../assets/img/crate-help.jpg)

Player crate commands need no permission except where noted. With `crates.yml → enabled: false` they are blocked.

| Command | Permission | Description |
|---|---|---|
| `/crate`, `/crate list` | – | GUI with all crates |
| `/crate preview <id>` | – | Rewards of a crate with chances (disabled crates: `votespeed.crate.preview.disabled`) |
| `/crate keys` | – | Your keys |
| `/crate claim` | – | Collect keys, rewards and pouches that could not be delivered |
| `/crate history` | `votespeed.crate.history` | Your latest wins – only if `crate-history.yml → player-view-enabled: true` |
| `/crate winners` | `votespeed.crate.winners` | Server-wide winners list – only if `crate-winners.yml → enabled: true` |
| `/crate help` | – | Help |

All player commands are in-game only.

## Admin commands

Need `votespeed.admin` (default: OP), except `history` (see below). "Player" in the column means the command must be
run in game.

### Crates

| Command | Player | Description |
|---|---|---|
| `/crate admin crate create <id>` | | Create an empty crate file (then edit it in the editor or the file). In the editor, "new crate" asks for Random/Selective. |
| `/crate admin crate delete <id>` | | Delete a crate and its file |
| `/crate admin crate give <id>` | yes | Give yourself a placeable crate item |
| `/crate admin crate place <id>` | yes | Turn the block you look at (≤ 5 blocks) into the crate |
| `/crate admin crate remove` | yes | Remove the crate you look at |
| `/crate admin crate reward give <crate> <reward> <player>` | | Give a reward directly (recorded as `ADMIN`) |

### Keys

| Command | Description |
|---|---|
| `/crate admin key give <key> <player\|all> [amount]` | Give keys (`all` = all online players) |
| `/crate admin key take <key> <player> [amount]` | Take virtual keys |
| `/crate admin key set <key> <player> <amount>` | Set virtual keys |

### Rerolls

| Command | Description |
|---|---|
| `/crate admin reroll give <crate> <player> [amount]` | Give extra rerolls for a crate |

### Pouches

| Command | Player | Description |
|---|---|---|
| `/crate admin pouch create <id>` | | Create an empty pouch (then edit it in the editor) |
| `/crate admin pouch give <id> [player\|all] [amount]` | without player: yes | Give pouches (to yourself without a player) |
| `/crate admin pouch delete <id>` | | Delete a pouch |
| `/crate admin pouch reward give <pouch> <reward> <player>` | | Give a pouch reward directly |

### Other

| Command | Description |
|---|---|
| `/crate admin editor` | In-game editor (player only) – [Editor](../crates/editor.md) |
| `/crate admin reload` | Reload crate files, keys, rarities, pouches, locations, history and winners settings |
| `/crate admin history <player> [crate]` | Win history of a player – needs `votespeed.crate.history.admin` or `votespeed.admin` and `admin-view-enabled: true` (player only) |
| `/crate admin help` | Admin help |

Keys, pouches and rewards for offline players or players with a full inventory are put into the claim queue.
