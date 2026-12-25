# Installation

![The plugins folder after the first start (selection of files)](../assets/img/installation-plugins-folder.png)

## Requirements

| | |
|---|---|
| Java | **21** or newer |
| Server | Paper, Spigot or Folia **1.21+** (the plugin uses `api-version: 1.21`) |
| Proxy (optional) | BungeeCord or Velocity |
| Vote site | An account on at least one server list (TopG, PlanetMinecraft, …) |

VoteSpeed has its own vote receiver. **Do not install Votifier or NuVotifier next to it** – both would try to use the
same port.

## Step 1 – Pick the JAR

| Server software | JAR |
|---|---|
| Paper (and forks that keep the Paper API) | `VoteSpeed-Bukkit-2.0.0.jar` |
| Spigot / CraftBukkit | `VoteSpeed-Spigot-2.0.0.jar` |
| Folia | `VoteSpeed-Folia-2.0.0.jar` |
| BungeeCord (proxy only) | `VoteSpeed-Bungee-2.0.0.jar` |
| Velocity (proxy only) | `VoteSpeed-Velocity-2.0.0.jar` |

Downloads: [GitHub releases](https://github.com/SpeedyAlpaca722-NEW/VoteSpeed/releases). Details in
[Choosing Your JAR](choosing-your-jar.md).

## Step 2 – Install

### Single server

1. Copy the JAR into `plugins/`.
2. Start the server once. VoteSpeed creates `plugins/VoteSpeed/`.
3. Read the console: on the first start a secure **token** is generated and written to `config.yml`
   (`receiver.tokens.default`). The console prints a startup report with the receiver port and all detected hooks.

### Network with a proxy

1. Proxy JAR into the proxy's `plugins/`, a backend JAR into every game server's `plugins/`.
2. Start everything once, then follow [Proxy Setup](../advanced/proxy-setup.md).
3. Vote sites must point to the **proxy** (its IP, port and token).

## Step 3 – Open the receiver port

The receiver listens on `receiver.port` (default **8192**, TCP). This port must be reachable from the internet.
On hosted servers (Pterodactyl, Multicraft, …) you usually have to add a port allocation in the panel and enter that
port in `config.yml`. With `auto-port-finder: true` VoteSpeed tries the next 9 ports if the configured one is busy –
check the console for the port it really uses.

## Step 4 – Register on the vote sites

On each vote site enter:

| Field | Value |
|---|---|
| Votifier host / IP | Your server's public IP (proxy IP in a network) |
| Votifier port | `receiver.port` (default `8192`) |
| Token (NuVotifier v2) | `receiver.tokens.default` from `config.yml` |
| Public key (Votifier v1, only old sites) | Content of `plugins/VoteSpeed/rsa/public.key` |

Then put your vote links into [`sites.yml`](../configuration/sites.md) and run `/vote admin reload`.

## Generated files

```
plugins/VoteSpeed/
├── config.yml            main configuration
├── sites.yml             vote sites (links, cooldowns)
├── rewards.yml           vote rewards, lootbag, VoteParty, milestones, top-voter rewards
├── gui.yml               vote GUI
├── shop.yml              vote shop
├── milestones.yml        milestones GUI
├── pinata.yml            PinataParty
├── crates.yml            crate GUIs + crate master switch
├── crates/starter.yml    example crate (one file per crate)
├── crate-keys.yml        crate keys
├── crate-rarities.yml    crate rarities
├── crate-pouches.yml     pouches (example only on a fresh install)
├── crate-history.yml     win history settings
├── crate-winners.yml     winners list + opening counter
├── crate-locations.yml   placed crates (written by the plugin)
├── lang/en.yml, de.yml   all messages
├── rsa/                  Votifier v1 key pair (never share private.key)
└── votes.db              SQLite database (when storage.type is sqlite)
```

All files are described in the [File Overview](../configuration/overview.md).

## Optional plugins

None of these are required. VoteSpeed detects them at startup (and each hook can be switched off in `config.yml` → `hooks`).

| Plugin | What VoteSpeed uses it for |
|---|---|
| PlaceholderAPI / MVdWPlaceholderAPI | `%votespeed_…%` placeholders in other plugins |
| Vault or VaultUnlocked + economy plugin | `[money]` rewards, shop money prices, crate opening fees, `/vote pool`, balance placeholder |
| LuckPerms | `[luckperms]` rewards (groups/permissions, also temporary) |
| Floodgate (Geyser) | Native Bedrock forms |
| TokenManager | `[tokens]` rewards |
| CrazyCrates / PhoenixCrates | `[crate]` / `[phoenixcrate]` key rewards |
| ItemsAdder / Oraxen / Nexo | Custom items in GUIs; ItemsAdder/Nexo also as crate models |
| ModelEngine / BetterModel | 3D crate models |
| DiscordSRV | Vote messages into a Discord channel |

## Next steps

- [Quick Start](quick-start.md)
- [How Voting Works](../features/how-voting-works.md)
