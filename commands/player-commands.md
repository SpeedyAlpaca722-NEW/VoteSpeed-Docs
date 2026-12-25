# Player Commands

All player permissions are granted to everyone by default (see [Permissions](permissions.md)).

## /vote

![Output of /vote help](../assets/img/command-help.jpg)

| Command | Permission | Description |
|---|---|---|
| `/vote` | `votespeed.vote` | Opens the vote GUI (if `vote-command.open-gui: true`, `gui.yml enabled` and `votespeed.gui`), otherwise sends clickable vote links. Bedrock players get a form. |
| `/vote help` | `votespeed.vote` | Help; commands of disabled features are hidden |
| `/vote gui` | `votespeed.gui` | Vote GUI ([gui.yml](../configuration/gui.md)) |
| `/vote stats` | `votespeed.stats` | Your statistics: total/daily/weekly/monthly votes, streak, best streak, points, last vote |
| `/vote stats <player>` | `votespeed.stats.other` (OP) | Statistics of another player (also from the console) |
| `/vote top <daily\|weekly\|monthly\|lastmonth\|all> [page]` | `votespeed.top` | Top voters of a period |
| `/vote next` | `votespeed.next` | Sites you can vote on now and the cooldowns of the others |
| `/vote points` | `votespeed.points` | Your vote points |
| `/vote shop` | `votespeed.shop` | Vote shop ([shop.yml](../configuration/shop.md)) |
| `/vote toggle` | `votespeed.toggle` | Turn vote broadcasts off/on for yourself |
| `/vote party` | `votespeed.party` | VoteParty progress |
| `/vote pool [amount]` | `votespeed.pool` | Pinata money pool: show progress / deposit ([PinataParty](../pinata/configuration.md#money-pool)) |
| `/vote rewards` | `votespeed.vote` | List of reward rules with their chance |
| `/vote history` | `votespeed.vote` | Your vote summary |
| `/vote claim` | `votespeed.vote` | Collect open vote rewards ([Vote Claims](../features/vote-claims.md)) |
| `/vote milestones` (`/vote milestone`) | `votespeed.milestones` | Milestones GUI ([Milestones](../features/milestones.md)) |

An unknown subcommand behaves like `/vote`. `/vote gui`, `/vote shop` and `/vote milestones` are blocked when the
respective GUI is disabled.

## /crate (alias /crates)

Player crate commands are described on [Crate Commands](crate-commands.md):
`/crate`, `/crate list`, `/crate preview <id>`, `/crate keys`, `/crate claim`, `/crate history`, `/crate winners`.

## Chat placeholders

Players with `votespeed.chat.placeholders` (default everyone) can write `%votespeed_…%` placeholders in chat, e.g.
`My streak: %votespeed_streak%`. Only VoteSpeed placeholders are replaced. Needs PlaceholderAPI.
