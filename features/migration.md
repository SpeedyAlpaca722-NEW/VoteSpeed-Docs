# Migrating from VotingPlugin

VoteSpeed can take over the player data of **VotingPlugin** (SQLite or MySQL): vote totals, points, streaks and the
time of each player's last vote on every site. It also reads your VotingPlugin sites and reward settings and tells you
exactly what is left to set up by hand.

## Before you start

- VotingPlugin's folder `plugins/VotingPlugin` must still be next to `plugins/VoteSpeed`. You can remove the plugin
  jar, the folder must stay until the migration is done.
- Only `DataStorage: SQLITE` and `DataStorage: MYSQL` can be read. Servers on very old flatfile storage must be
  converted by an older VotingPlugin version first. PostgreSQL is not supported.
- VoteSpeed never writes to VotingPlugin's database or files.

## Commands

All need `votespeed.admin` and work from the console.

| Command | Description |
|---|---|
| `/vote admin migrate votingplugin` | **Dry run**: reads everything, changes nothing, writes the report |
| `/vote admin migrate votingplugin confirm` | Imports the data (a backup is saved first) |
| `/vote admin migrate votingplugin confirm force` | Imports again after an earlier import |

Always run the dry run first and read the report. The import runs in the background and prints a short summary.

## What is transferred

| VotingPlugin | VoteSpeed |
|---|---|
| Name, UUID | Player name (a placeholder `VP-xxxxxxxx` if VotingPlugin has none) |
| All-time, daily, weekly and monthly votes | Total, daily, weekly and monthly votes |
| Points | Points |
| Day streak, best day streak, last streak update | Current streak, best streak, streak date (in your VoteSpeed time zone) |
| Last vote time per site | Last vote time per site, so vote cooldowns carry over |
| Broadcasts switched off | Broadcasts switched off |

VotingPlugin only stores *when* a player last voted on a site, not how often. The per-site counters in VoteSpeed
therefore start at 0. The player's total is still correct.

VotingPlugin sites are matched to the sites in your `sites.yml` by their service name (known spellings such as
`planetminecraft.com` are recognised).

### Players who already exist in VoteSpeed

Nothing is lowered. For every value the higher one wins, the name stays, and the later streak date is kept. Running
the import twice would therefore not double anything, but it could bring back points a player has already spent, so a
second run needs `force`.

## What is not transferred

The report lists these with real numbers from your data:

- Pending offline votes and stored offline rewards
- Vote party contributions
- Players hidden from the top list (`TopVoterIgnore`)
- Highest and last day/week/month totals, week and month streaks, vote shop limits, reminders, milestone limits,
  per-server points and the vote log

## The report and the sites file

Both are written to `plugins/VoteSpeed/migration/`.

- `votingplugin-report-<date>.txt` – players, what could not be transferred, how every VotingPlugin site was matched
  (already in `sites.yml`, new, or disabled), an analysis of each site's rewards and of `SpecialRewards.yml`.
- `votingplugin-sites.yml` – ready to paste: the sites VoteSpeed does not have yet, in `sites.yml` format. Cooldowns are
  rounded up to whole hours. Your own `sites.yml` is never changed.

### Rewards are analysed, not converted

For every site the report shows what VotingPlugin gives. Console commands and messages are marked `COPY` and can go
into a rule in `rewards.yml` (`%player%` works the same). Everything else (money, items, commands run as the player,
advanced reward settings) is marked `MANUAL`. For each section of `SpecialRewards.yml` the report names the VoteSpeed
feature to rebuild it with (milestones, vote party, streak rules, top voter rewards) or says that there is none.

## Tested with

Automated tests use a database built to match VotingPlugin's table layout, and the commands were run on Paper, Spigot
and Folia against such a database. A real VotingPlugin installation and MySQL were not available for testing, so
send us the report if something in your data looks wrong.
