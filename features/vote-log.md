# Vote Log

The vote log records what happened to every vote that reaches your server. When a player says "I voted and got nothing",
one command tells you why.

```
/vote admin log                    # the latest votes of all players
/vote admin log <player> [count]   # the latest votes of one player (count 1-50, default 15)
```

Permission: `votespeed.admin`. The name must be the one the vote site sends.

![The vote log with one vote that came too soon](../assets/img/vote-log.jpg)

## Results

| Result | Meaning |
|--------|---------|
| Counted | The vote was saved and the rewards were processed |
| Ignored: too soon (anti-duplicate) | The same site voted again within `anti-duplicate.ignore-seconds` |
| Ignored: player was offline | `require-online` is on and the player was not online |
| Rejected: invalid player name | The name sent by the vote site is not a valid player name |
| Rejected: no UUID found | No UUID could be found for the name |
| Failed: database error | The database was not reachable, the vote was **not** counted |
| Counted, but a reward step failed | The vote is saved, but a reward, message or follow-up step failed (see the console) |

Votes under an unknown site name are counted and appear with that name. Add it to `sites.yml`, see [Health Check](admin-check.md).

## Settings

```yaml
vote-log:
  enabled: true
  keep-days: 90     # older entries are deleted automatically, 0 = keep forever
```

`/vote admin reload` applies both values.

## Privacy and safety

- Only time, player name, UUID, site name and result are stored. **No IP addresses and no tokens.**
- Entries are written in the background. A slow or failing database can never delay or stop a vote. If the log falls
  behind it drops entries and warns in the console.
- Texts are cleaned before they are stored, so a vote site cannot put colour codes or placeholders into your chat.
- `/vote admin reset <player>` also deletes that player's log entries, `/vote admin reset all` deletes the whole log.
- The log is part of backups (`/vote admin backup`) and moves with the database. Restoring a backup made before this
  feature replaces the log with the empty one from that backup.
- With `keep-days` the table stays small. A server with 1,000 votes a day stores about 90,000 short rows.
