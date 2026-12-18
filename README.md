# VoteSpeed

VoteSpeed is an all-in-one vote plugin for Minecraft servers. It ships its own NuVotifier-compatible vote receiver,
so you do **not** need Votifier or NuVotifier. Around voting it offers points, a shop, streaks, VoteParty, milestones,
top-voter rewards, a full **crate system** and the **PinataParty** event.

| Platform | Supported |
|---|---|
| Paper (and forks such as Purpur) | ✔ (reference build) |
| Spigot | ✔ |
| Folia | ✔ |
| BungeeCord / Waterfall | ✔ (vote receiver + forwarding) |
| Velocity | ✔ (vote receiver + forwarding) |

Requirements: **Java 21**, Minecraft **1.21+** (built against the 1.21.11 API).

## Feature overview

**Voting**
- Built-in vote receiver (Votifier v1 with RSA keys and v2 with tokens), with rate limit, replay protection and IP whitelist
- Vote sites with links, cooldowns and a vote GUI (`/vote`), clickable chat links and native Bedrock forms
- Reward rules with conditions (site, streak, every N votes, first vote of the day), random pools and chances
- Offline votes are queued and paid out on the next join, or stored as claims (`/vote claim`)
- Vote points with a GUI shop, vote streaks, VoteParty, one-time milestones with their own GUI
- Automatic rewards for the top daily/weekly/monthly voters
- Lucky vote, vote combo, scheduled and manual double-point events, daily lootbag
- Login and periodic vote reminders, vote broadcasts, Discord webhook / DiscordSRV messages
- Multi-server support: shared MySQL, proxy forwarding, gamemodes with "claim once" rewards

**Crates** (built in, no extra plugin needed)
- Crates as blocks in the world, virtual and physical keys, pouches (openable items)
- Weighted rewards with rarities, win limits, alternative rewards, guaranteed milestone rewards
- 33 GUI opening styles, 82 world animations, idle particle effects, holograms, custom block/model engines
- Reroll, mass-open, selective (choose-your-reward) crates, opening fees and cooldowns
- Win history, server-wide winners list, PlaceholderAPI statistics, full in-game editor

**PinataParty**
- A mob that spawns after a vote goal, a VoteParty, a money pool, a schedule or a command
- Players hit it for rewards; configurable movement, abilities, boss bar, countdown, rarities and leaderboard

## Where to start

1. [Installation](getting-started/installation.md) – put the right JAR on your server
2. [Quick Start](getting-started/quick-start.md) – first vote in 10 minutes
3. [How Voting Works](features/how-voting-works.md) – what happens when a vote arrives
4. [Commands](commands/player-commands.md) and [Permissions](commands/permissions.md)

Something not working? See [Troubleshooting](support/troubleshooting.md) and [Known Limitations](support/known-limitations.md).
