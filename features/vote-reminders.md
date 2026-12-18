# Reminders & Broadcasts

## Vote reminders

```yaml
# config.yml
reminder:
  enabled: true
  login-reminder: true      # message shortly after joining
  periodic:
    enabled: false          # repeating reminder for everybody online
    interval-minutes: 60
```

A reminder is only sent to players who can vote on at least one site right now (site cooldown from
[`sites.yml`](../configuration/sites.md) is over). The messages are `vote-reminder-login` and
`vote-reminder-periodic` in the language file; `%count%` is the number of available sites.

## Vote broadcast

After each processed vote, every online player who has broadcasts enabled receives the `vote-broadcast` message
(placeholders as in rewards: `%player%`, `%service%`, `%totalVotes%`, `%streak%`, …).

- `/vote toggle` (permission `votespeed.toggle`) switches the broadcast off/on for yourself. The setting is stored.
- There is no global switch: `effects.broadcast.enabled` in `config.yml` is not read (see
  [Known Limitations](../support/known-limitations.md)). Players can only opt out individually.

A reward rule can additionally send its own `broadcast-message` (see [Rewards](../configuration/rewards.md)).

## Other join messages

About one second after joining, VoteSpeed

- runs queued offline rewards and tells the player how many were paid,
- redeems pending crate claims (keys, rewards, pouches that could not be delivered),
- tells the player how many vote claims are waiting (`/vote claim`).

## Title, action bar and sound effects

`config.yml` contains an `effects` section (title, action bar, sound). **These effects are currently not played** –
see [Known Limitations](../support/known-limitations.md). To show something to the voter today, use reward commands,
e.g. a `title` or `playsound` console command in `rewards.yml`:

```yaml
rewards:
  default:
    commands:
      - "title %player% title {\"text\":\"Thank you!\",\"color\":\"gold\"}"
      - "playsound minecraft:entity.player.levelup master %player%"
```
