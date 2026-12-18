# Vote Sites (sites.yml)

This file defines all voting sites your server is listed on. Each site appears in the Vote GUI and `/vote` command.

**Location:** `plugins/VoteSpeed/sites.yml`

## Structure

```yaml
sites:
  - serviceName: "TopG"
    displayName: "&eTopG"
    voteUrl: "https://topg.org/minecraft-servers/your-server/vote"
    cooldown-hours: 24
```

## Options Per Site

| Option | Description | Required |
|---|---|---|
| `serviceName` | Identifier of the site. Should match the service name the vote site sends (see below). | Yes |
| `displayName` | Display name shown in the GUI and messages. Supports `&` color codes. | Yes |
| `voteUrl` | The voting URL. Players are sent this link when they click in the GUI. | Yes |
| `cooldown-hours` | Hours until the player can vote on this site again – used by the GUI status, `/vote next`, reminders and the `sites_*`/`can_vote`/`next_vote_in` placeholders. | Yes |

## Important Rules

- **Service name matching:** the name sent by the vote site is compared case-insensitively with `serviceName`.
  For the pre-configured sites VoteSpeed also knows common variants (e.g. `topg.org`, `minecraft-mp.com`,
  `planet-minecraft`) and maps them to the names below. For any other site use exactly the name the site sends.
- Votes from sites that are **not** in `sites.yml` are still counted and rewarded; they just do not appear in the GUI.
- **Only sites with a non-empty `voteUrl`** are shown in the GUI and `/vote` list. Set `voteUrl: ""` to hide a site.
- Sites are displayed in the GUI in the order they appear in this file.

## Pre-Configured Sites

VoteSpeed ships with these sites pre-configured (URLs empty by default):

| Service Name | Site | Link Format |
|---|---|---|
| `TopG` | [topg.org](https://topg.org) | Dashboard → Voting Code → Simple Link |
| `MinecraftServerList` | [minecraft-server-list.com](https://minecraft-server-list.com) | Edit Server → Voting Link |
| `PlanetMinecraft` | [planetminecraft.com](https://planetminecraft.com) | Manage Server → Vote Link |
| `MinecraftServers` | [minecraftservers.org](https://minecraftservers.org) | Edit Server → Vote URL |
| `MinecraftMP` | [minecraft-mp.com](https://minecraft-mp.com) | Edit Server → Vote Link |
| `ServerPact` | [serverpact.com](https://serverpact.com) | Edit Server → Vote Link |
| `TrackyServer` | [trackyserver.com](https://trackyserver.com) | Edit Server → Vote URL |
| `MinecraftServerEU` | [minecraft-server.eu](https://minecraft-server.eu) | Edit Server → Vote Link |
| `BestMCServers` | [best-minecraft-servers.co](https://best-minecraft-servers.co) | Edit Server → Vote URL |

## Adding a New Site

To add a site not in the default list:

```yaml
sites:
  # ... existing sites ...

  - serviceName: "MyCustomSite"
    displayName: "&dMy Custom Site"
    voteUrl: "https://example.com/vote/my-server"
    cooldown-hours: 12
```

## Hiding a Site

To temporarily hide a site without deleting it, set the URL to empty:

```yaml
  - serviceName: "TopG"
    displayName: "&eTopG"
    voteUrl: ""           # <-- Empty = hidden from GUI and /vote
    cooldown-hours: 24
```

The site will still process incoming votes, but it won't appear in the GUI.

## Finding Your Service Name

If votes aren't being matched to the correct site, enable debug mode to see what service name is being sent:

```yaml
# In config.yml
receiver:
  debug: true
```

Then vote (or use the test button of the vote site) and check the console. Every processed vote is logged like:

```
[Vote] ✓ Steve voted on TopG (total 12, streak 3)
```

With `debug: true` the raw vote (protocol, address and service name) is logged too. Use that service name as
`serviceName`. Turn debug off again afterwards. `/vote admin debug` toggles it without editing the file.
