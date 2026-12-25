# PinataParty – Overview

PinataParty spawns a mob (the "piñata") that players hit for rewards. It runs around, dodges, jumps and uses
abilities; when it has taken enough hits it bursts and rewards everybody who hit it.

![Players hitting the piñata](../assets/img/pinata-event.jpg)

Everything is configured in `plugins/VoteSpeed/pinata.yml` ([Configuration](configuration.md),
[Rewards](rewards.md)). Admin commands: [Pinata Commands](commands.md).

> `pinata.yml` ships with `enabled: true`. While it is enabled, a **VoteParty spawns a piñata instead of paying the
> `voteparty-rewards`**. Set `enabled: false` if you want classic VoteParty rewards only.

## How a piñata is triggered

| Trigger | Condition |
|---|---|
| **Pinata vote counter** | every vote counts; at `votes-needed` a countdown starts and the counter resets. Needs `auto-summon.enabled: true` and at least one spawn location. |
| **VoteParty** | when the VoteParty target is reached ([VoteParty](../features/voteparty.md)). Also needs `auto-summon.enabled: true`. |
| **Money pool** | players pay into a pool with `/vote pool <amount>`; when it is full a piñata spawns |
| **Scheduled events** | at fixed times (and days) |
| **Commands** | `/vote admin pinata spawn/summon/party`, or the pinata GUI |

The vote counter and the VoteParty are independent – both can trigger.

## What happens

1. `votes-reached` rewards run (vote goal only), then the **countdown** starts: boss bar, sound each second,
   `countdown-start` rewards, optional chat countdown (`spawn-countdown`).
2. At the end the piñata spawns at a spawn location (`spawn-locations`, RANDOM or SEQUENTIAL),
   `countdown-end` and `spawn` rewards run, a title is shown (`spawn-title`).
3. Players hit it. Each hit removes hit points (1, or more with `votespeed.pinata.hitamount.N`) and may run `hit`
   rewards and an ability.
4. At 0 hit points: `last-hit` reward for the last hitter, `die` rewards for every contributor, death message,
   fireworks, death sound. The last hitter's destroy counter and piñata streak go up.
5. If nobody kills it within `mob.life-span-seconds`, it disappears **without** rewards.

Only one countdown runs at a time; `max-concurrent` limits active piñatas (party spawns ignore it). The automatic
spawn cooldown (`spawn-cooldown`) does not apply to command spawns.

## Types and rarities

The mob type comes from `advanced.entity-type` (or a random type with `advanced.random-type: true`):
`LLAMA`, `ENDERMAN`, `CREEPER`, `SHEEP`, `PIG`, `COW`, `CHICKEN`, `RABBIT`, `SLIME`, `MAGMA_CUBE`, `WITCH`,
`ZOMBIE`, `SKELETON`, `SPIDER`, `GUARDIAN`, `SHULKER`, `BLAZE` (`TRADER_LLAMA` is treated as `LLAMA`).

> Set the type with `advanced.entity-type` (or `/vote admin pinata type <type>`). `mob.entity-type` from old files
> is only read when `advanced.entity-type` is missing.

The rarity (`advanced.rarity`, or random with `advanced.random-rarity: true`) multiplies the hit points:

| Rarity | Hit points × |
|---|---|
| COMMON | 1.0 |
| UNCOMMON | 1.5 |
| RARE | 2.5 |
| EPIC | 4.0 |
| LEGENDARY | 8.0 |
| MYTHIC | 16.0 |

`%rarity%` and `%type%` can be used in pinata rewards.

## Statistics and placeholders

| Placeholder | Value |
|---|---|
| `%votespeed_pinata_destroyed%` | piñatas the player destroyed (last hit) |
| `%votespeed_pinata_streak%` | current destroy streak (resets when somebody else destroys one) |
| `%votespeed_pinata_streak_best%` | best streak |
| `%votespeed_pinata_active%` | `true`/`false` |
| `%votespeed_pinata_count%` | active piñatas |
| `%votespeed_pinata_votes_current%` / `_needed` | pinata vote counter |

`/vote admin pinata top` shows the top destroyers.

## Developer events

`PinataSpawnEvent` and `PinataDieEvent` – see [Developer API](../advanced/developer-api.md).
