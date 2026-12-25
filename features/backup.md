# Backups and Moving the Database

VoteSpeed can back up its database to a file, restore it, and restore a single player. The same file works for
**SQLite and MySQL**, so it is also the way to move from one to the other without losing data.

## What a backup contains

Everything VoteSpeed keeps in its database: votes and statistics per player and site, streaks, points, vote history,
pending rewards, vote claims, milestones, virtual keys, crate openings, crate claims and history, reroll and cooldown
data, reward win counters, lootbag draws, the VoteParty counter and the money pool.

**Not included:** the files in the plugin folder (`config.yml`, `rewards.yml`, `crates/`, `crate-*.yml` …). Copy the
plugin folder for those.

A backup contains player names and UUIDs but no tokens, keys or passwords. Keep the files private anyway.

## Commands

![Output of /vote admin backup list](../assets/img/backup-list.jpg)

All need `votespeed.admin` and work from the console.

| Command | Description |
|---|---|
| `/vote admin backup create` | Saves a backup now |
| `/vote admin backup list` | Shows the saved backups, newest first |
| `/vote admin backup restore <file>` | Restores **all** data from a backup |
| `/vote admin backup restore <file> <player>` | Restores only the data of one player |

Backups are written to the `backups` folder in the plugin folder as `votespeed-<kind>-<date>_<time>.json.gz`
(`manual`, `auto` or `pre-restore`). Use Tab to complete file names.

## Automatic backups

```yaml
backup:
  enabled: true
  interval-hours: 24     # time between automatic backups
  keep: 7                # automatic backups to keep, older ones are deleted
```

- The first backup runs shortly after the start, but only if the last automatic one is older than the interval, so
  restarts do not pile up files.
- Only automatic backups are deleted. Manual and `pre-restore` backups stay until you delete them.
- `/vote admin reload` applies changed settings.
- Failures are shown in the console. A failed backup never affects the server.
- With several servers on one MySQL every server writes its own backups. Set `backup.enabled: false` on all but one.

## Restoring

1. `/vote admin backup restore <file>` first only explains what will happen.
2. Run it again with `confirm` at the end to really restore:
   `/vote admin backup restore <file> confirm`, or for one player
   `/vote admin backup restore <file> <player> confirm`.

What happens:

- The file is checked first. A file that is not a VoteSpeed backup, or comes from a newer VoteSpeed, is rejected and
  nothing changes.
- A `pre-restore` backup of the **current** state is saved first, so a restore can itself be undone.
- Everything is restored in one database transaction. If anything fails, the database stays as it was.
- **All data:** every VoteSpeed table is replaced by the state in the file. Data created after the backup is gone.
- **One player:** only the rows of that player are replaced (votes, points, streak, history, keys, claims …). Other
  players and global values such as the VoteParty counter are not touched. If the player had no data in the backup,
  their current data is removed.
- Cached player data is dropped, so the restored values are used immediately.

Restore with no players online when possible, and with several servers on one MySQL stop the other servers or keep
them empty, because a restore changes the shared data for all of them.

## Moving from SQLite to MySQL (or back)

1. `/vote admin backup create` on the old setup and keep the file from the `backups` folder.
2. Stop the server, set `storage.type` to `mysql` (see [Database](../advanced/database.md)) and start it. VoteSpeed
   creates the empty tables.
3. Copy the file into the `backups` folder of the plugin (the name must start with `votespeed-`).
4. `/vote admin backup restore <file> confirm`.

Going back from MySQL to SQLite works the same way.
