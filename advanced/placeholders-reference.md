# Placeholders Reference

There are two kinds of placeholders:

- **PlaceholderAPI placeholders** `%votespeed_<id>%` for scoreboards, tab lists, holograms … – listed on this page.
  With MVdWPlaceholderAPI use `{votespeed_<id>}` (fixed ids only). Setup: [PlaceholderAPI](../integrations/placeholderapi.md).
- **Internal placeholders** like `%player%` inside VoteSpeed's own files – see the [list at the end](#internal-placeholders).

## Player statistics

| Placeholder | Value |
|---|---|
| `%votespeed_total%` | total votes |
| `%votespeed_daily%` / `_weekly%` / `_monthly%` | votes today / this week / this month |
| `%votespeed_streak%` | current streak (days) |
| `%votespeed_best_streak%` | best streak |
| `%votespeed_points%` | vote points |
| `%votespeed_shop_balance%` | vote points (same as `points`) |
| `%votespeed_balance%` | money balance from the economy plugin (`0` without economy) |
| `%votespeed_last_vote%` | date of the last vote (`date-format`, `timezone` from `config.yml`) or `Never` |
| `%votespeed_last_vote_ago%` | e.g. `5m ago`, `3h 12m ago`, `2d 4h ago` or `Never` |
| `%votespeed_pending_rewards%` | open vote claims |

## Rankings

Ranks, top lists and the `server_*` numbers are cached for about 10 seconds, so scoreboards and holograms can refresh
often without querying the database each time. Players hidden with `/vote admin top ignore` do not count in vote ranks.

| Placeholder | Value |
|---|---|
| `%votespeed_total_rank%` | rank by total votes, e.g. `#4` |
| `%votespeed_daily_rank%` / `_weekly_rank%` / `_monthly_rank%` | rank in the period |
| `%votespeed_points_rank%` | rank by points |

## Top voters

| Placeholder | Value |
|---|---|
| `%votespeed_top_<N>_name%` / `%votespeed_top_<N>_votes%` | all-time place N (1–10) |
| `%votespeed_top_daily_<N>_name%` / `_votes%` | today |
| `%votespeed_top_weekly_<N>_name%` / `_votes%` | this week |
| `%votespeed_top_monthly_<N>_name%` / `_votes%` | this month |

An empty place shows `---` (name) and `0` (votes).

## Vote sites

| Placeholder | Value |
|---|---|
| `%votespeed_sites_total%` | number of vote sites |
| `%votespeed_sites_available%` | sites the player can vote on now |
| `%votespeed_sites_voted%` | sites still on cooldown |
| `%votespeed_can_vote%` | `true` / `false` |
| `%votespeed_next_vote_in%` | time until the next site is available, or `Now` |

## Server

| Placeholder | Value |
|---|---|
| `%votespeed_server_total_votes%` | all votes ever |
| `%votespeed_server_daily_votes%` / `_weekly_votes%` / `_monthly_votes%` | votes in the period |
| `%votespeed_server_online_voters%` | number of players who voted today |

## VoteParty

| Placeholder | Value |
|---|---|
| `%votespeed_party_current%` | votes collected |
| `%votespeed_party_needed%` | votes needed |
| `%votespeed_party_remaining%` | votes missing |
| `%votespeed_party_progress%` | percent, e.g. `74%` |
| `%votespeed_party_progressbar%` | bar of 10 `█`/`░` characters |
| `%votespeed_party_active%` | `true` when the goal is reached |

## Bonus events and milestones

| Placeholder | Value |
|---|---|
| `%votespeed_double_active%` | `true` while double rewards are active |
| `%votespeed_multiplier%` / `%votespeed_double_multiplier%` | current multiplier, e.g. `2.0x` |
| `%votespeed_combo_current%` | votes today (combo count) |
| `%votespeed_combo_multiplier%` | current combo multiplier, e.g. `1.5x` |
| `%votespeed_milestone_completed%` | number of claimed milestones |
| `%votespeed_milestone_next%` | votes needed for the next milestone, or `MAX` |
| `%votespeed_milestone_current%` | e.g. `37/50`, or `MAX` |
| `%votespeed_milestone_progress_pct%` | e.g. `74%` (`100%` when all are done) |

## Crates (per player)

| Placeholder | Value |
|---|---|
| `%votespeed_crate_keys_<key>%` | virtual keys of that key id |
| `%votespeed_crate_keys_total%` | all virtual keys |
| `%votespeed_crate_openings_<crate>%` | openings of that crate |
| `%votespeed_crate_openings_total%` | all openings |
| `%votespeed_crate_pending%` | open crate claims |
| `%votespeed_crate_milestone_remaining_<crate>%` | openings until the next crate milestone (`-` if none) |
| `%votespeed_crate_milestone_reward_<crate>%` | name of the next milestone reward |
| `%votespeed_crate_milestone_progress_<crate>%` | e.g. `37/50` |
| `%votespeed_crate_milestone_bar_<crate>%` | progress bar |

## Crates (server-wide)

Need `placeholders.enabled: true` in `crate-winners.yml`; they also work without a player.

| Placeholder | Value |
|---|---|
| `%votespeed_winner_<N>_<field>%` | N-th latest win |
| `%votespeed_winner_<T>d_<N>_<field>%` | only wins of the last T days |
| `%votespeed_winner_crate_<id>_<N>_<field>%` | only wins from one crate (pouches: `pouch_<id>`) |
| `%votespeed_winner_rarity_<r>_<N>_<field>%` | only one rarity |
| `%votespeed_winner_count%` | number of recorded wins (also `_<T>d`, `_crate_<id>`) |
| `%votespeed_server_crate_openings%` / `%votespeed_server_crate_openings_<crate>%` | openings server-wide |
| `%votespeed_topopener_<N>_<name\|count\|uuid>%` / `%votespeed_topopener_<crate>_<N>_…%` | most crate openings |

Fields: `player`, `uuid`, `reward`, `reward_plain`, `crate`, `crate_plain`, `crate_id`, `rarity`, `rarity_plain`,
`rarity_id`, `source`, `ago`, `time`, `timestamp`, `batch`. The filters can be combined in the order
`<T>d_`, `crate_<id>_`, `rarity_<r>_`. Details: [History & Winners](../crates/history-and-winners.md#placeholders).

## PinataParty

| Placeholder | Value |
|---|---|
| `%votespeed_pinata_destroyed%` | piñatas the player destroyed |
| `%votespeed_pinata_streak%` / `%votespeed_pinata_streak_best%` | piñata streak / best |
| `%votespeed_pinata_active%` | `true` if votes have been collected toward the next piñata or a piñata is alive |
| `%votespeed_pinata_count%` | piñatas alive right now |
| `%votespeed_pinata_votes_current%` / `%votespeed_pinata_votes_needed%` | votes toward the next piñata |

## Internal placeholders

These work only inside VoteSpeed's own files. Each page lists the ones that apply:

| Where | Page |
|---|---|
| reward commands and messages (`%player%`, `%service%`, `%streak%`, `%totalVotes%` …) | [Rewards](../configuration/rewards.md#placeholders) |
| vote GUI | [GUI](../configuration/gui.md#template-placeholders) |
| shop | [Shop](../configuration/shop.md#available-placeholders-in-lore) |
| milestones GUI | [milestones.yml](../configuration/milestones.md) |
| VoteParty | [VoteParty](../features/voteparty.md) |
| crate rewards, holograms, history | [Crate Rewards](../crates/rewards.md), [Crate Files](../crates/crate-files.md), [History & Winners](../crates/history-and-winners.md) |
| piñata texts and rewards | [Piñata Configuration](../pinata/configuration.md), [Piñata Rewards](../pinata/rewards.md) |
| language file | [Language](../configuration/language.md) |
