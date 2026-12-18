# Permissions

The permissions are the same on Paper, Spigot and Folia.

## Players (default: everyone)

| Permission | Allows |
|---|---|
| `votespeed.vote` | `/vote`, `/vote help`, `/vote rewards`, `/vote history`, `/vote claim` |
| `votespeed.gui` | vote GUI (`/vote gui`, `/vote` with `open-gui`) |
| `votespeed.stats` | `/vote stats` |
| `votespeed.top` | `/vote top` |
| `votespeed.next` | `/vote next` |
| `votespeed.points` | `/vote points` |
| `votespeed.shop` | `/vote shop` |
| `votespeed.toggle` | `/vote toggle` |
| `votespeed.party` | `/vote party` |
| `votespeed.pool` | `/vote pool` (pinata money pool) |
| `votespeed.milestones` | `/vote milestones` |
| `votespeed.chat.placeholders` | `%votespeed_…%` placeholders in own chat messages (needs PlaceholderAPI) |
| `votespeed.crate.history` | `/crate history` (if enabled in `crate-history.yml`) |
| `votespeed.crate.winners` | `/crate winners` (if enabled in `crate-winners.yml`) |
| `votespeed.pinata.hit` | hit piñatas – only checked if `hit-engine.hit-permission.enabled: true` |
| `votespeed.crate` | declared, currently not checked anywhere |

Crate opening, `/crate list`, `/crate preview`, `/crate keys` and `/crate claim` need no permission. A single crate
or pouch can require one with its own `permission:` option.

## Admins (default: OP)

| Permission | Allows |
|---|---|
| `votespeed.admin` | all `/vote admin` and `/crate admin` commands, update notification on join; includes `votespeed.admin.pinata` |
| `votespeed.admin.pinata` | `/vote admin pinata …` and the pinata admin GUI |
| `votespeed.stats.other` | `/vote stats <player>` |
| `votespeed.crate.history.admin` | `/crate admin history` without full admin rights |
| `votespeed.crate.history.copy` | right-click in the admin history to give yourself a win |
| `votespeed.crate.massopen.*` | all mass-open tiers |

## Special (default: nobody, not even OPs)

| Permission | Effect |
|---|---|
| `votespeed.crate.massopen.<N>` | mass-open tier with index `N` (0-based position in `mass-open.tiers`; index 0 is always free) |
| `votespeed.pinata.hitamount.<2-10>` | hits per swing (the highest allowed value ≤ `max-hit-amount` is used) |
| `votespeed.pinata.hitamount.*` | all hit amounts 2–10 |
| `votespeed.crate.winners.hide` | your wins are hidden from the winners list (checked at the moment of the win) |
| `votespeed.crate.preview.disabled` | preview disabled crates |
| `votespeed.pouch.preview.disabled` | preview disabled pouches |

`votespeed.crate.massopen.*` is granted to OPs by default.

## Permissions from configuration

- Crate/pouch `permission:` – needed to open that crate/pouch.
- Crate `reroll.groups` – extra rerolls for players with the given permissions.
- Pinata reward entries `permission:` and `hit-engine.hit-permission.permission`.
- `crate-winners.yml → hide.permission-holders.permission`.

## Proxy

`/bvote` needs `votespeed.admin` on the proxy, or the player must be listed in `admin-players`
([Proxy Commands](proxy-commands.md)).

## LuckPerms examples

```
lp group default permission set votespeed.shop false
lp group vip permission set votespeed.crate.massopen.1 true
lp group vip permission set votespeed.pinata.hitamount.2 true
lp group moderator permission set votespeed.crate.history.admin true
```
