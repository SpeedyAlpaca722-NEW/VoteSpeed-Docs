# FAQ

## General

### Do I need NuVotifier or Votifier?

No. VoteSpeed has its own receiver (Votifier v1 and v2). Remove Votifier/NuVotifier – both would use the same port.

### Which JAR do I need?

Paper → `VoteSpeed-Bukkit` (the Paper build), Spigot → `VoteSpeed-Spigot`, Folia → `VoteSpeed-Folia`, BungeeCord → `VoteSpeed-Bungee`,
Velocity → `VoteSpeed-Velocity`. Details: [Choosing your JAR](../getting-started/choosing-your-jar.md).

### Which Minecraft and Java versions?

Java 21+, servers 1.21+ ([Installation](../getting-started/installation.md#requirements)).

### Does it work on a network?

Yes – the proxy receives the votes and forwards them to the backends ([Proxy Setup](../advanced/proxy-setup.md)).

### Do Bedrock players work?

Yes. With Floodgate on the backend they get forms for the vote menu, shop and milestones ([Bedrock](../advanced/bedrock-support.md)).

## Setup

### How do I find the correct site name?

Enable `receiver.debug: true` (or `/vote admin debug`), vote once and read the console line. Put that name into
`sites.yml → serviceName`. Case does not matter ([Sites](../configuration/sites.md)).

### Where is my token?

`config.yml → receiver.tokens.default`. A value of `CHANGE_ME` is replaced by a random token at the first start.

### How do I test without a vote site?

`/vote admin simulate <player> <site>` – it runs the whole vote pipeline and gives **real** rewards.

### Which changes need a restart?

Most files are reloaded with `/vote admin reload` or `/crate admin reload`. A restart is needed for: receiver
settings, `storage`, `crates.yml`, `pinata.yml → enabled` and any proxy config. Table:
[Configuration Overview](../configuration/overview.md).

### How do I change the language?

`config.yml → language: de` (or `en`) and `/vote admin reload` ([Language](../configuration/language.md)).

## Rewards

### Why does `[money]` do nothing in some sections?

Reward prefixes (`[money]`, `[luckperms]`, `[tokens]`, `[crate]`, `[phoenixcrate]`) work in all vote reward
sections and in PinataParty rewards, but not in crate reward commands – use e.g. `eco give %player% 100` there
([Rewards](../configuration/rewards.md#reward-prefixes)).

### Do offline players get their rewards?

Yes, unless `require-online: true`. Prefix rewards are paid immediately, normal commands when the player joins. With
`claims.mode: claim` the player collects everything with `/vote claim` ([How voting works](../features/how-voting-works.md#_5-offline-players)).

### How do I give VoteSpeed crate keys as a vote reward?

`crate admin key give <key> %player% 1` as reward command ([Crates](../crates/overview.md)).

## Crates

### I changed `crates.yml`, but nothing happened

`crates.yml` is only read at startup – restart the server. Crate files in `crates/`, keys, rarities and pouches are
reloaded with `/crate admin reload`.

### Is `chance` a percentage?

No, it is a weight. A reward with weight 10 is twice as likely as one with 5, whatever the total
([Crate Rewards](../crates/rewards.md)).

### Some crate options do nothing

Options that had no effect were either implemented or removed; old files that still contain them load without errors.
What is left is listed in [Known Limitations](known-limitations.md).

## PinataParty

### I enabled the piñata but nothing happens

`pinata.yml → enabled` is only read at startup – restart the server ([PinataParty](../pinata/overview.md)).

### The piñata has the wrong mob type

The mob type comes from `advanced.entity-type`; `mob.entity-type` is ignored ([Configuration](../pinata/configuration.md)).

## Integrations

### Placeholders are shown as text

Install PlaceholderAPI and use `%votespeed_<id>%`. Check the id in the [Placeholders Reference](../advanced/placeholders-reference.md).

### Economy is not detected

Vault (or VaultUnlocked) **and** an economy plugin (e.g. EssentialsX) must be installed ([Economy](../integrations/economy.md)).
