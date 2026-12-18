# Troubleshooting

Start with the console: at startup VoteSpeed prints a report with every module (receiver, database, hooks, crates,
piñata …) and marks problems. Most problems below show up there.

## Receiver and votes

| Problem | Cause / solution |
|---|---|
| `Could not bind to …` or `No free port in range …` | The port is used by another program (often NuVotifier). Remove it or change `receiver.port`. With `auto-port-finder: true` VoteSpeed tries the next 9 ports – then use the port shown in the console on the vote site. |
| `Votifier port is negative, the receiver will not start.` | Intended on backends behind a proxy (`port: -1`). On a single server set a real port. |
| Vote site says "connection refused" / timeout | Port not open in the firewall or not allocated in the hosting panel; wrong IP; server offline. |
| Vote site says the token/key is wrong | Use `receiver.tokens.default` (v2) or `rsa/public.key` (v1). After changing the token in `config.yml` a restart is needed. |
| Vote arrives but the site is not in `/vote` | The site name differs from `sites.yml`. Read the name in the console and use it as `serviceName`. The vote is still counted. |
| `Vote ignored: invalid player name` | The vote site sent a name that is not a valid Minecraft name. |
| `Vote skipped: could not resolve a UUID` | The player never joined and the server cannot look up the name. |
| Votes are ignored as duplicates | Same player and same site within `anti-duplicate.ignore-seconds` (default 300). |
| Offline votes are ignored | `require-online: true` |

Testing: `/vote admin simulate <player> <site>` processes a vote without the network.

## Rewards

| Problem | Cause / solution |
|---|---|
| No reward at all | Check `rewards.yml` syntax (console after `/vote admin reload`); conditions of the rule; `chance` (whole numbers, 0–100). |
| `[money]`, `[luckperms]` … show "Unknown command" | Prefixes do not work in PinataParty rewards and crate reward commands – use the plugin's console command there. |
| `[money]` does nothing | No economy found: Vault/VaultUnlocked + economy plugin needed, `hooks.economy.enabled: true`. |
| `[luckperms] permission …` does nothing | A duration is required (`… permission essentials.fly 1h`). |
| Offline player got no messages | Messages are only sent to online players; commands are paid. |
| Player gets nothing with claims | `claims.mode: claim` – the player has to use `/vote claim`. |

## GUIs and commands

| Problem | Cause / solution |
|---|---|
| `/vote` shows links instead of the GUI | Player lacks `votespeed.gui` or `open-gui: false`. |
| "No permission" | Check [Permissions](../commands/permissions.md). |
| Custom items show as normal items | Custom items only work in `gui.yml`/`shop.yml`, the plugin must be installed and its hook enabled. |
| Bedrock players get chest GUIs | Floodgate missing on the backend ([Bedrock](../advanced/bedrock-support.md)). |
| `/vote shop` says "feature disabled" | `shop.yml → enabled: false` |

## Crates

| Problem | Cause / solution |
|---|---|
| Changes in `crates.yml` have no effect | Restart needed. Crate files: `/crate admin reload`. |
| Clicking a crate does nothing | Check the console for errors in the crate file; is the location set (`/crate admin crate place`)? Player has the needed `permission`? Cooldown active? |
| "No key" although the player has keys | The crate accepts other key ids; physical keys must be the exact key item. |
| Animation does not play | A world animation needs a placed crate; GUI styles open an inventory. See [Animations](../crates/animations.md). |
| Hologram missing | `hologram.enabled`, a placed location, and the world loaded. |

## PinataParty

| Problem | Cause / solution |
|---|---|
| No piñata spawns | `enabled: true` needs a restart; check `votes-needed`, spawn locations and the console. |
| Players cannot hit | `hit-engine.hit-permission.enabled` with a permission the players lack, or a protection plugin cancels the damage. |

## Database

| Problem | Cause / solution |
|---|---|
| VoteSpeed disables itself at startup | Database connection failed – check host, port, user, password, database name. |
| Values differ between servers | Several servers on one MySQL with cache: see [Database → Cache](../advanced/database.md#cache). |
| Votes counted twice in a network | Set `forwarding.gamemodes` on the proxy and `server.gamemode` on the backends ([Proxy Setup](../advanced/proxy-setup.md#shared-database-and-gamemodes)). |

## Proxy

See [Proxy Setup → Troubleshooting](../advanced/proxy-setup.md#troubleshooting).

## Reporting a bug

Include: the VoteSpeed JAR and version, server software and version, the startup report from the console, the
relevant config section **without** tokens, passwords or webhook URLs, and the steps to reproduce.
