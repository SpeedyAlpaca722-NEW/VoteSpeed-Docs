# History, Winners & Opening Counter

**Every** crate and pouch win is recorded in the database, whatever the settings below say. The settings only
decide who can look at the records.

Times use `timezone` and `date-format` from `config.yml`.

## Win history – `crate-history.yml`

```yaml
player-view-enabled: false   # /crate history – players see their own latest wins
admin-view-enabled: true     # /crate admin history <player> [crate]
retention-days: 0            # delete older entries (0 = keep forever)
```

| Command | Permission | Needs |
|---|---|---|
| `/crate history` | `votespeed.crate.history` (default: everyone) | `player-view-enabled: true` |
| `/crate admin history <player> [crate]` | `votespeed.crate.history.admin` or `votespeed.admin` (default: OP) | `admin-view-enabled: true` |

In the admin view **left-click** prints the details of an entry in chat, **right-click** gives you the same win
(items and commands) – this needs `votespeed.crate.history.copy` (default: OP).

The GUI (`gui:` section): `title` (empty = language file, `%player%`), `size`, `entries`, `entry-slots`,
`fill-empty`, `previous-page`/`next-page` slots, `filter` (crate filter: click = next, right-click = previous;
`selected-prefix` / `unselected-prefix`), `close-button` (always at `size − 5`).

What an entry shows:

```yaml
player-view:          # own entries for players
  show-time: false
  show-crate: false
  show-source: false
  show-commands: false   # careful: reveals console commands
admin-view:
  show-time: true
  show-crate: true
  show-source: true
  show-keys: true
  show-money: true
  show-commands: true
  show-rarity: true
  show-player: true
```

Sources: `BLOCK` (normal opening), `INSTANT`, `INSTANT_ALL`, `MASS_OPEN`, `SELECTIVE`, `POUCH`, `REROLL`,
`CLAIM`, `ADMIN`.

## Winners list – `crate-winners.yml`

![The winners list](../assets/img/crate-winners.jpg)

A server-wide list of the latest wins: `/crate winners` (permission `votespeed.crate.winners`, default everyone).

```yaml
enabled: false              # turns on /crate winners
hide:
  admin-grants: true        # hide wins given with /crate admin … reward give
  permission-holders:
    enabled: true
    permission: "votespeed.crate.winners.hide"   # decided at the moment of the win
anonymize:
  enabled: false
  name: "&7???"
placeholders:
  enabled: true
  cache-seconds: 30
  max-entries: 50
sources:
  crates:
    starter:
      rarities: []           # empty = all rarities
    legendary_crate:
      rarities: [epic, legendary]
  pouches:
    starter_pouch:
      rarities: []
```

- **Only crates and pouches listed under `sources` are shown.** Add new crates here.
- With a rarity list, only wins with exactly these rarities are shown. Rewards without a rarity appear with an
  empty list or with the entry `none`.
- Unknown crate, pouch or rarity ids in `sources` produce a console warning on reload.

GUI: `title`, `size`, `entries`, `entry-slots`, `fill-empty`, `close-button`, page buttons, and three filters that
switch on click – `time` (`options` in days, `0` = all time, `default` = index of the start option), `rarity` and
`source` (all / only crates / only pouches / each source). Each filter has `enabled`, `slot`, `material`, `name`.
`entry:` decides what is shown (`show-player`, `show-crate`, `show-rarity`, `show-time`, `show-source`).

## Opening counter

```yaml
# crate-winners.yml
open-counter:
  enabled: false
  show-in-list: true          # in /crate list
  show-in-preview: true       # in the preview
  show-player-total: true     # "You opened this crate 37 times"
  show-server-total: false    # "Opened 4812 times on the server"
  show-next-milestone: true   # "13 more openings until the milestone"
```

## Placeholders

Player and crate placeholders work without these settings; the global ones need
`crate-winners.yml → placeholders.enabled: true`. Full list: [Placeholders](../advanced/placeholders-reference.md#crates-server-wide).

| Placeholder | Example value |
|---|---|
| `%votespeed_winner_1_player%` | name of the latest winner |
| `%votespeed_winner_1_reward%` | reward name of the latest win |
| `%votespeed_winner_7d_rarity_legendary_1_player%` | latest legendary winner in the last 7 days |
| `%votespeed_winner_crate_starter_3_reward%` | 3rd latest reward from crate `starter` |
| `%votespeed_winner_count_7d%` | number of shown wins in the last 7 days |
| `%votespeed_server_crate_openings%` | all openings on the server |
| `%votespeed_topopener_1_name%` / `_count` | player with the most openings |
