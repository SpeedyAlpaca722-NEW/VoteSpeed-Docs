# Milestones

Milestones are **one-time rewards for total votes** (for example 10, 50 and 100 votes). Each milestone can be received
only once per player; claimed milestones are stored in the database.

![The milestones GUI and the tooltip of one milestone](../assets/img/milestones-gui.png)

## Enable

```yaml
# config.yml
milestones:
  enabled: true
```

## Define milestones – `rewards.yml`

```yaml
milestones:
  - id: votes_10
    required-votes: 10
    commands:
      - "give %player% diamond 1"
    player-message: "&aMilestone reached: &e%milestone_votes% votes&a!"
    broadcast-message: "&e%player% &7reached &e%milestone_votes% &7votes!"
  - id: votes_50
    required-votes: 50
    commands:
      - "give %player% diamond_block 1"
```

| Key | Meaning |
|---|---|
| `id` | Unique name. Never change it after players claimed it – the id is what is stored. |
| `required-votes` | Total votes needed |
| `commands` | Console commands |
| `player-message` | Optional, replaces the language message `milestone-reached` |
| `broadcast-message` | Optional, replaces the language message `milestone-broadcast` (sent to all online players) |

Placeholders: `%player%`, `%totalVotes%`, `%streak%`, `%milestone%` (id), `%milestone_votes%` (required votes).
Reward prefixes such as `[money]` work in milestone commands ([Reward prefixes](../configuration/rewards.md#reward-prefixes)).

## How players get them

- **Automatically on vote** – if the player is online when the vote arrives, every reached and not yet claimed
  milestone is paid out.
- **In the GUI** – `/vote milestones` (permission `votespeed.milestones`) shows all milestones with progress.
  Reached milestones that were not paid yet (e.g. the player was offline) can be claimed with a click.
  Bedrock players get a form.

The look of the GUI is configured in [`milestones.yml`](../configuration/milestones.md).

## Placeholders

| Placeholder | Value |
|---|---|
| `%votespeed_milestone_completed%` | Number of claimed milestones |
| `%votespeed_milestone_next%` | Votes needed for the next unclaimed milestone (`MAX` if none) |
| `%votespeed_milestone_current%` | e.g. `37/50` |
| `%votespeed_milestone_progress_pct%` | e.g. `74%` |

> Do not confuse these with **crate milestones** (guaranteed rewards after N crate openings), see
> [Opening](../crates/opening.md#milestones), or **pinata streak milestones**, see [Pinata Configuration](../pinata/configuration.md).
