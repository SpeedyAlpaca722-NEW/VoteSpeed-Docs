# Choosing Your JAR

VoteSpeed is released as one JAR per platform. Install **exactly one** VoteSpeed JAR per server.

## Game servers

| JAR | For | Notes |
|---|---|---|
| `VoteSpeed-Bukkit-2.0.0.jar` | Paper (and forks that keep the Paper API) | Reference build, recommended. Messages use Adventure. |
| `VoteSpeed-Spigot-2.0.0.jar` | Spigot, CraftBukkit | Same features, uses the Spigot API. |
| `VoteSpeed-Folia-2.0.0.jar` | Folia | Uses the region/entity schedulers. Paper/Spigot JARs do not run on Folia. |

The Paper build is called **VoteSpeed-Bukkit**. All three contain the full feature set (voting, crates, PinataParty,
GUIs, hooks).

## Proxies

| JAR | For | Notes |
|---|---|---|
| `VoteSpeed-Bungee-2.0.0.jar` | BungeeCord | Vote receiver + forwarding to backends, `/bvote`, `/vote` |
| `VoteSpeed-Velocity-2.0.0.jar` | Velocity | Same as BungeeCord, config is `config.properties` |

A proxy JAR never replaces the backend JAR: every backend that should process votes still needs Paper/Spigot/Folia
VoteSpeed. See [Proxy Setup](../advanced/proxy-setup.md).

## Decision guide

```
Do you use BungeeCord or Velocity?
├── yes → proxy JAR on the proxy + backend JAR on every game server
└── no  → backend JAR only

Which game server software?
├── Paper → VoteSpeed-Bukkit
├── Spigot         → VoteSpeed-Spigot
└── Folia          → VoteSpeed-Folia
```

## Do not

- install two VoteSpeed JARs on one server,
- install a proxy JAR on a game server (or the other way round),
- install Votifier/NuVotifier in addition – VoteSpeed already contains the receiver.
