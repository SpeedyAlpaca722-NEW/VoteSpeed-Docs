# VoteSpeed

All-in-one vote plugin for Minecraft servers: built-in vote receiver, rewards, points shop, streaks, VoteParty, crates and the PinataParty event. No Votifier or NuVotifier needed.

<div class="chips">
<span class="chip accent">Latest v2.0.0</span><span class="chip">Minecraft 1.21+</span><span class="chip">Java 21</span><span class="chip">Paper</span><span class="chip">Folia</span><span class="chip">Spigot</span><span class="chip">BungeeCord</span><span class="chip">Velocity</span>
</div>

<div class="btns">
<a class="btn primary" href="#/getting-started/installation">Get started</a>
<a class="btn" href="https://github.com/SpeedyAlpaca722-NEW/VoteSpeed/releases" target="_blank" rel="noopener">Download</a>
<a class="btn" href="#/support/troubleshooting">Troubleshooting</a>
</div>

![VoteSpeed: voting, crates and PinataParty in one plugin](assets/img/hero.jpg)

## At a glance

- **Votes:** built-in receiver for Votifier v1 (RSA) and v2 (tokens), with rate limit and connection limits (IP whitelist on proxies)
- **Rewards:** rules with conditions, random pools and chances; offline votes are queued or stored as claims (`/vote claim`)
- **Points and shop:** vote points, a GUI shop, streaks, VoteParty and one-time milestones
- **Crates:** built in, with 33 GUI opening styles, 82 world animations and a full in-game editor
- **PinataParty:** a mob event with rewards, boss bar and leaderboard
- **Networks:** shared MySQL, proxy forwarding and gamemodes with "claim once" rewards
- **Requirements:** Java 21 and Minecraft 1.21+ (built against the 1.21.11 API)

## Quick start

<div class="steps">
<a class="step" href="#/getting-started/installation"><b>Install</b><span>Put the right JAR on your server and start it.</span></a>
<a class="step" href="#/getting-started/quick-start"><b>Set up your first vote</b><span>Add a vote site and receive a test vote in 10 minutes.</span></a>
<a class="step" href="#/configuration/rewards"><b>Choose the rewards</b><span>Define what a vote gives, with conditions and chances.</span></a>
</div>

## Browse the docs

<div class="grid">
<a href="#/getting-started/installation"><b>Getting Started</b><span>Installation, quick start, choosing your JAR.</span></a>
<a href="#/features/how-voting-works"><b>Voting</b><span>Rewards, points, shop, streaks, VoteParty, milestones.</span></a>
<a href="#/crates/overview"><b>Crates</b><span>Keys, rewards, animations, pouches and the editor.</span></a>
<a href="#/pinata/overview"><b>PinataParty</b><span>The mob event: setup, rewards and commands.</span></a>
<a href="#/configuration/overview"><b>Configuration</b><span>Every config file explained.</span></a>
<a href="#/commands/player-commands"><b>Commands & Permissions</b><span>Player, admin, crate and proxy commands.</span></a>
<a href="#/integrations/placeholderapi"><b>Integrations</b><span>PlaceholderAPI, Vault, LuckPerms, DiscordSRV and more.</span></a>
<a href="#/advanced/proxy-setup"><b>Advanced</b><span>Proxy setup, Bedrock, database, developer API.</span></a>
<a href="#/support/faq"><b>Support</b><span>FAQ, troubleshooting and known limitations.</span></a>
</div>

## Everything it includes

<details class="acc">
<summary>Voting</summary>

- Vote sites with links, cooldowns and a vote GUI (`/vote`), clickable chat links and native Bedrock forms
- Reward rules with conditions (site, streak, every N votes, first vote of the day), random pools and chances
- Offline votes are queued and paid out on the next join, or stored as claims
- Vote points with a GUI shop, vote streaks, VoteParty, one-time milestones with their own GUI
- Automatic rewards for the top daily, weekly and monthly voters
- Lucky vote, vote combo, scheduled and manual double-point events, daily lootbag
- Login and periodic vote reminders, vote broadcasts, Discord webhook and DiscordSRV messages
- Multi-server support: shared MySQL, proxy forwarding, gamemodes with "claim once" rewards

</details>

<details class="acc">
<summary>Crates</summary>

- Crates as blocks in the world, virtual and physical keys, pouches (openable items)
- Weighted rewards with rarities, win limits, alternative rewards, guaranteed milestone rewards
- 33 GUI opening styles, 82 world animations, idle particle effects, holograms, custom block and model engines
- Reroll, mass-open, selective (choose-your-reward) crates, opening fees and cooldowns
- Win history, server-wide winners list, PlaceholderAPI statistics, full in-game editor

</details>

<details class="acc">
<summary>PinataParty</summary>

- A mob that spawns after a vote goal, a VoteParty, a money pool, a schedule or a command
- Players hit it for rewards; configurable movement, abilities, boss bar, countdown, rarities and leaderboard

</details>

<details class="acc">
<summary>Supported platforms</summary>

| Platform | Supported |
|---|---|
| Paper (forks that keep the Paper API should work) | ✔ (reference build) |
| Spigot | ✔ |
| Folia | ✔ |
| BungeeCord | ✔ (vote receiver + forwarding) |
| Velocity | ✔ (vote receiver + forwarding) |

</details>
