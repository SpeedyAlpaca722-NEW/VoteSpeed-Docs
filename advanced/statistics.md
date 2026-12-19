# Usage Statistics (bStats)

VoteSpeed uses the public [bStats](https://bstats.org) service to count how many servers use the plugin and which
platforms and versions are popular. The data is anonymous and aggregated. It is **on by default** and you can turn
it off at any time.

## What is sent

bStats sends its standard data (server software and version, Java version, operating system, number of players,
plugin version). VoteSpeed adds these charts. They only contain categories and on/off values, never free text:

| Chart | Content |
|---|---|
| Platform | Paper, Spigot, Folia, BungeeCord or Velocity |
| Enabled features | which features are switched on (for example Points, VoteParty, Shop, Crates, PinataParty, Forwarding) |
| Storage type, claims mode, forwarding method, language, vote processing | the selected mode from a fixed list (for example `sqlite` or `mysql`); anything else is reported as `other` |
| Config options | enabled options grouped by area (Votes, Rewards, Network, Integrations, Pinata) |

**Never sent:** IP addresses, player names or UUIDs, chat messages, passwords, tokens, webhook URLs, server
addresses, ports, world or crate names, or any other text from your configuration.

## Turn it off

bStats has one global switch for the whole server (all plugins). Set `enabled: false` in
`plugins/bStats/config.yml` and restart the server. The file is created on the first start.

```yaml
enabled: false
```

To see exactly what is sent, set `logSentData: true` in the same file. The data then appears in the console.
