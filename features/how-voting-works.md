# How Voting Works

This page explains what VoteSpeed does from the moment a vote site sends a vote until the player has the reward.

## 1. Receiving

The built-in receiver listens on `receiver.host`:`receiver.port` (default `0.0.0.0:8192`) and accepts

- **Votifier v2** (NuVotifier tokens, `receiver.tokens`) – used by almost all current vote sites,
- **Votifier v1** (RSA, key pair in `plugins/VoteSpeed/rsa/`) – unless `receiver.disable-v1-protocol: true`.

A token set to `CHANGE_ME` or left empty is replaced by a secure random token on start and saved into `config.yml`.
You can define several tokens (`receiver.tokens.<name>`), e.g. one per vote site.

Built-in protection (fixed defaults on game servers, configurable on proxies): rate limit (20 votes/minute,
burst 5), at most 50 concurrent connections, 10 s connection timeout. Forwarded votes from a proxy are
signed and a repeated signature is rejected ([Proxy Setup](../advanced/proxy-setup.md)).

## 2. Checks

| Check | Result if it fails |
|---|---|
| Player name valid (Minecraft name rules) | vote dropped, console warning |
| Player UUID resolvable | vote dropped (online players use their UUID, offline players the server's offline-player lookup) |
| `require-online: true` and player offline | vote dropped |
| `anti-duplicate`: same player **and** same site again within `ignore-seconds` (default 300) | vote ignored, player gets `duplicate-vote-ignored` |

The site name sent by the vote site is matched against `sites.yml` (`serviceName`, case-insensitive). VoteSpeed also
knows common aliases of popular sites (for example Minecraft-MP sending `minecraft-server`).

## 3. Statistics

Stored in the database (SQLite or MySQL):

- total, daily, weekly and monthly votes,
- last vote time per site (used by `/vote next` and the site cooldowns),
- streak and best streak ([Vote Streaks](vote-streaks.md)),
- vote points (`points.per-vote` + streak bonus, see [Vote Points & Shop](vote-points-and-shop.md)),
- vote history (`/vote history`).

With `performance.async-vote-processing: true` (default) this database work runs off the main thread. Rewards and
messages always run on the main thread (Folia: on the player's region).

## 4. Rewards and follow-ups (in this order)

![Messages of one vote in the chat](../assets/img/vote-chat.jpg)

1. **Reward rules** from `rewards.yml` – every matching rule, then the `default` rule ([Rewards](../configuration/rewards.md))
2. **Daily lootbag** item ([Daily Lootbag](daily-lootbag.md))
3. **Bonus points** from vote combo / double rewards ([Bonus Events](bonus-events.md))
4. **Lucky vote** (online players only)
5. **Milestones** ([Milestones](milestones.md), online players only)
6. **Combo message**
7. **VoteParty counter** ([VoteParty](voteparty.md))
8. **Pinata vote counter** and the `player-vote` pinata rewards ([PinataParty](../pinata/overview.md))
9. Message `vote-received` to the player, vote **broadcast** to all players who have broadcasts enabled (`/vote toggle`)
10. **Discord** message ([Discord Notifications](discord-webhook.md))
11. A `VotifierEvent` for other plugins ([Developer API](../advanced/developer-api.md))

## 5. Offline players

| Setting | What happens to an offline vote |
|---|---|
| `require-online: true` | The vote is ignored completely. |
| `claims.mode: instant` (default) | Statistics are updated. Prefix rewards (`[money]`, `[luckperms]`, …) run immediately, plain console commands are queued and run when the player joins (about one second after the join). |
| `claims.mode: claim` | Everything is stored as one claim that the player collects with `/vote claim` ([Vote Claims](vote-claims.md)). |

Lucky vote and milestones need the player to be online when the vote arrives; missed milestones can be claimed later
in `/vote milestones`.

## Testing

- `/vote admin simulate <player> <site>` runs the full pipeline without network (player must have joined before).
- `receiver.debug: true` (or `/vote admin debug`) logs incoming connections and packets, see [Debug Mode](../support/debug.md).
