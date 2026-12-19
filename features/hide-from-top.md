# Hiding Players from the Top Lists

Admins, test accounts or players who cheated can be hidden from the vote top lists, so they neither show up there nor
win a top-voter reward.

| Command | What it does |
|---------|--------------|
| `/vote admin top ignore <player>` | Hides the player |
| `/vote admin top unignore <player>` | Shows the player again |
| `/vote admin top list` | Lists the hidden players |

Permission: `votespeed.admin`. The player must have joined the server before, so a misspelled name never creates a stray entry.

## What changes and what does not

Hidden players disappear from:

- `/vote top` (daily, weekly, monthly, last month, all time)
- the top placeholders (for example `%votespeed_top_1_name%`)
- the top-voter rewards at the end of a period (the next player moves up)

Nothing else changes. Their votes, points, streaks and normal vote rewards stay as they are, and the pinata rankings
are not affected. Unhiding brings the player back with all their votes.

The setting is stored in the database (`player_settings`), included in backups and moved along with the database.
An existing database gets the new column automatically on the first start. A full player reset (`/vote admin reset`)
also removes the hidden flag of that player.

When you migrate from VotingPlugin, players marked there with `TopVoterIgnore` are hidden here too.
