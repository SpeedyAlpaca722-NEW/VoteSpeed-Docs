# Known Limitations

This page lists what does not work as you might expect. Everything else in this documentation describes working
behaviour.

## Behaviour to know

- **Proxy `/bvote reload`** applies the config without a restart. Only when the receiver settings (host, port, tokens,
  security) changed, the receiver is replaced; the port is released and bound again right away, so a connection is
  only refused if it arrives in these milliseconds ([Proxy Commands](../commands/proxy-commands.md)).
- **Forwarded votes** wait in a queue (`forwarding.queue`) until a player is online on the target server. The proxy
  cannot see whether the backend processed the vote (plugin missing, wrong channel or secret).
- **Player cache** with several servers on one MySQL no longer overwrites newer values, but a server can **show**
  slightly outdated values for up to `expiry-seconds` ([Database](../advanced/database.md#cache)).
- **Piñata `once` rewards** have no player, so reward prefixes (`[money]`, ...) run only as plain console commands there
  ([Piñata Rewards](../pinata/rewards.md)).
- **Bedrock forms** need the Floodgate API; with only Geyser on the server, forms are detected but cannot be sent
  ([Bedrock](../advanced/bedrock-support.md#troubleshooting)).
- **Folia:** the piñata glow colour is not applied, because Folia has no scoreboard teams. The piñata still glows.
  When a plugin cancels `PinataSpawnEvent` on Folia, the command reply still says "spawned"; the cancel is only logged
  in the console.
