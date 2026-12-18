# DiscordSRV

If [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/) is installed, VoteSpeed can post a message to
Discord for every vote through DiscordSRV's bot.

```yaml
# config.yml
hooks:
  discordsrv:
    enabled: true
    channel: "vote-notifications"                       # optional, this is the default
    message-template: "**%player%** voted on **%service%**!"   # optional, this is the default
```

- `channel` is the name of a channel from DiscordSRV's own `Channels` setting
  (e.g. `Channels: {"global": "000…", "vote-notifications": "123…"}`). If DiscordSRV does not know the name, the
  message goes to DiscordSRV's **main** channel.
- `message-template` supports the same placeholders as vote reward messages (`%player%`, `%service%`, `%totalVotes%`, `%streak%` …,
  see [Rewards](../configuration/rewards.md#placeholders)).
- `channel` and `message-template` are not in the default `config.yml` – add them yourself if you want to change
  them.

## DiscordSRV or webhook?

Only **one** Discord provider is active (chosen at startup):

1. DiscordSRV – if `hooks.discordsrv.enabled: true` and DiscordSRV is installed and ready.
2. otherwise the [built-in webhook](../features/discord-webhook.md) – if `discord.enabled: true` and a real URL is set.
3. otherwise no Discord messages.

The console shows the chosen provider at startup. If you want the webhook although DiscordSRV is installed, set
`hooks.discordsrv.enabled: false`.

If sending through DiscordSRV fails once, VoteSpeed stops using it until the next restart (console warning).
