# Anonymous Usage Statistics

VoteSpeed counts how many servers use the plugin. For this it sends a small anonymous heartbeat to the plugin
developer's statistics server. It is **on by default** and you can turn it off at any time.

## What is sent

| Data | Example |
|---|---|
| random server ID | `0b9c6a52-6a4c-4a86-9d3a-2f6a1f2f6c11` |
| plugin version | `2.0.0` |
| platform | `paper`, `spigot`, `folia`, `bungee`, `velocity` |
| Minecraft version | `1.21.11` (empty on proxies) |
| Java version | `21` |
| number of online players | `12` |
| heartbeat interval | `5` |

**Never sent:** IP addresses (the statistics server does not store the IP of your server either), player names or
UUIDs, your configuration, vote data, secrets, tokens or passwords.

The server ID is a random UUID. It is stored in `plugins/VoteSpeed/statistics-id.txt` and is not derived from your
hardware, IP or server name. Delete the file to get a new ID.

The startup report shows a *Statistics* line with the host that receives the data whenever data is sent.

## Turn it off

```yaml
# config.yml (Velocity: config.properties as statistics.enabled=false)
statistics:
  enabled: false
```

Run `/vote admin reload` (proxy: `/bvote reload`) or restart. VoteSpeed sends one last "offline" message so the
server is not counted as online. After that nothing leaves your server.

## Optional: share the address

```yaml
statistics:
  share-address: true
  name: "My Server"
  address: "play.example.com:25565"
  max-players: 0     # 0 = server limit
```

Only if you set `share-address: true` and enter a name and address yourself, these three values are sent in addition.
They appear in the developer's private server list. Without `share-address` they are never transmitted. Local and
private addresses (`localhost`, `127.*`, `10.*`, `192.168.*`, `172.16-31.*`, `*.local`) are not accepted.

## Behaviour

- Sending runs in a background thread, never on the main thread or a region thread. If the statistics server is not
  reachable nothing happens to your server: the console shows the first error once as a warning.
- The first heartbeat is sent 30 seconds after the start, then every `interval-minutes` (1-60, default 5).
- Only `https://` addresses are used (`http://` only for `localhost` tests).

## bStats

Besides the statistics above, VoteSpeed uses the public [bStats](https://bstats.org) service, which shows
aggregated charts such as server software, plugin versions and player counts. bStats is independent of the
VoteSpeed statistics and has its own switch.

VoteSpeed adds these charts to bStats. They only contain categories and on/off values, never free text:

| Chart | Content |
|---|---|
| Platform | Paper, Spigot, Folia, BungeeCord or Velocity |
| Enabled features | which features are switched on (for example Points, VoteParty, Shop, Crates, PinataParty, Forwarding) |
| Storage type, claims mode, forwarding method, language, vote processing | the selected mode from a fixed list (for example `sqlite` or `mysql`); anything else is reported as `other` |
| Config options | enabled options grouped by area (Votes, Rewards, Network, Integrations, Pinata) |

**Never sent:** IP addresses, player names or UUIDs, chat messages, passwords, tokens, webhook URLs, server
addresses, ports, world or crate names, or any other text from your configuration.

To turn bStats off for the whole server (all plugins), set `enabled: false` in `plugins/bStats/config.yml` and
restart the server.
