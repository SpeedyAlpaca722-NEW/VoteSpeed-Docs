# Admin Commands

All `/vote admin` commands need `votespeed.admin` (default: OP) and work from the console unless noted.

| Command | Description |
|---|---|
| `/vote admin` / `… help` | Admin help |
| `/vote admin reload` | Reloads `config.yml`, language, `rewards.yml` (+ external files), `sites.yml`, `gui.yml`, `shop.yml`, `milestones.yml`, milestones and top-voter rewards. Does **not** reload `pinata.yml` or crate files. |
| `/vote admin debug` | Toggles debug output (same as `receiver.debug`, not saved) |
| `/vote admin debug report` | Writes `debug-report.txt` into the plugin folder (versions, modes, on/off switches, no secrets or player data), see [Debug Mode](../support/debug.md) |
| `/vote admin top <ignore\|unignore\|list> [player]` | Hides players from the vote top lists and top-voter rewards, see [Hiding Players](../features/hide-from-top.md) |
| `/vote admin log [player] [count]` | Shows what happened to the latest votes (counted, ignored, failed), see [Vote Log](../features/vote-log.md) |
| `/vote admin check` | Checks receiver, sites, database and backups and says what to fix, see [Health Check](../features/admin-check.md) |
| `/vote admin backup <create\|list\|restore>` | Backs up and restores the database (all data or one player), see [Backups](../features/backup.md) |
| `/vote admin migrate votingplugin [confirm]` | Imports players, streaks and site times from VotingPlugin (dry run without `confirm`), see [Migration](../features/migration.md) |
| `/vote admin simulate <player> <service>` | Processes a test vote exactly like a real one (rewards, statistics, VoteParty, pinata counter …). The player must have joined the server before. |
| `/vote admin points <set\|add\|remove> <player> <amount>` | Change vote points |
| `/vote admin votes <set\|add\|remove> <player> <amount>` | Change total votes |
| `/vote admin streak <set\|add\|remove> <player> <amount>` | Change the vote streak |
| `/vote admin reset <player>` | Reset all vote data of a player |
| `/vote admin reset all` | Reset the vote data of **all** players. Asks for confirmation first: run `/vote admin reset all confirm` within 30 seconds. Cannot be undone |
| `/vote admin info <player>` | UUID, totals, periods, streak, points, last vote, votes per site |
| `/vote admin overview <player>` | Votes today and open/claimed vote claims (with gamemode) |
| `/vote admin double on [minutes] [multiplier]` | Start a double-rewards event (default 60 minutes, ×2.0) ([Bonus Events](../features/bonus-events.md)) |
| `/vote admin double off` | End the manual double-rewards event |
| `/vote admin pinata …` | Pinata management, needs `votespeed.admin.pinata` ([Pinata Commands](../pinata/commands.md)) |

Amounts must be whole numbers ≥ 0.

> `simulate` really pays rewards and changes statistics. Use a test account.

## Crate admin commands

See [Crate Commands](crate-commands.md#admin-commands) (`/crate admin …`).

## Proxy commands

See [Proxy Commands](proxy-commands.md) (`/bvote …`).
