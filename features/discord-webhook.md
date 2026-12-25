# Discord Notifications

VoteSpeed can post a message to Discord for every processed vote. It picks **one** provider at startup:

![Vote messages in Discord with the default text (illustration)](../assets/img/discord-message.png)

1. **DiscordSRV** – if DiscordSRV is installed and `hooks.discordsrv.enabled: true`
2. **Webhook** – otherwise, if `discord.enabled: true` and a real webhook URL is set
3. nothing

## Webhook

```yaml
# config.yml
discord:
  enabled: true
  webhook-url: "https://discord.com/api/webhooks/…"   # keep this secret
  embed-color: "#FFD700"
  message: "%player% voted on %service%! (Total: %totalVotes%)"
```

The message is sent as an embed (description = `message`, colour = `embed-color`). Placeholders are the reward
placeholders: `%player%`, `%uuid%`, `%service%`, `%streak%`, `%bestStreak%`, `%totalVotes%`, `%dayVotes%`,
`%weekVotes%`, `%monthVotes%`, `%points%`. The request is sent asynchronously.

The default URL (containing `YOUR_WEBHOOK_URL`) is ignored, so nothing is sent until you enter a real URL.

> Treat the webhook URL like a password. Anyone who has it can post into your channel.

## DiscordSRV

See [DiscordSRV](../integrations/discordsrv.md). When DiscordSRV is active the webhook settings are not used.
