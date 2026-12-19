# Developer API (Events)

VoteSpeed fires Bukkit events that other plugins can listen to. There is no published Maven artifact – add the
VoteSpeed JAR of your platform as a `provided`/`compileOnly` dependency and declare `softdepend: [VoteSpeed]`.

## VotifierEvent

Fired on the main thread after a vote was processed (statistics saved, rewards given, messages sent). Votes that were
rejected (e.g. duplicates within `anti-duplicate.ignore-seconds`) do not fire it.

| Platform JAR | Class |
|---|---|
| Paper | `de.votespeed.bukkit.model.VotifierEvent` |
| Spigot | `de.votespeed.spigot.model.VotifierEvent` |
| Folia | `de.votespeed.folia.model.VotifierEvent` |

> This is **not** NuVotifier's `com.vexsoftware.votifier.model.VotifierEvent`. Plugins that only listen to the
> NuVotifier event do not receive VoteSpeed votes.

`getVote()` returns `de.votespeed.core.model.Vote`:

| Method | Value |
|---|---|
| `getServiceName()` | vote site name |
| `getUsername()` | player name |
| `getAddress()` | address sent by the site |
| `getTimeStamp()` | timestamp sent by the site |

```java
@EventHandler
public void onVote(de.votespeed.bukkit.model.VotifierEvent event) {
    var vote = event.getVote();
    getLogger().info(vote.getUsername() + " voted on " + vote.getServiceName());
}
```

The event is not cancellable – rewards are already given when it fires.

## Piñata events

Package `de.votespeed.shared.pinata.party.api`:

| Event | When | Notes |
|---|---|---|
| `PinataSpawnEvent` | right after a piñata entity was spawned | `Cancellable`: cancelling removes the entity and its holograms/boss bar again, no piñata is registered (no rewards, no counter). The console logs it and `/vote admin pinata spawn`/`summon` report that nothing was spawned. `getWrapper()` is `null` |
| `PinataDieEvent` | when a piñata dies | fired by all three server JARs, just before the entity is removed |

Common methods (`PinataEvent`): `getEntity()` (the `LivingEntity`), `getLocation()`, `getWrapper()`,
`hasWrapper()`.
