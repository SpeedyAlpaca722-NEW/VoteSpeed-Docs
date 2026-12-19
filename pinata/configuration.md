# Pinata Configuration – `pinata.yml`

Reload with `/vote admin pinata reload` (`/vote admin reload` does not reload `pinata.yml`).

Options marked **(no effect)** are not read by the plugin – see
[Known Limitations](../support/known-limitations.md#options-without-effect).

## General

```yaml
enabled: true            # master switch (also makes VoteParty spawn a piñata)
auto-summon:
  enabled: true          # false = vote counter and VoteParty do not spawn piñatas
votes-needed: 20         # votes for the pinata vote counter
amount: 1                # piñatas per event
max-concurrent: 3        # max active piñatas
event-type: AUTO_SUMMON  # (no effect)
```

## Mob

```yaml
mob:
  name: '&6&lPiñata &c❤ %health%'   # %health% = remaining hits, %maxHealth% = maximum
  health: 10                         # hits needed (× rarity multiplier)
  multiply-health-per-player: false  # health × online players …
  max-multiplied-health: 200         # … but at most this
  life-span-seconds: 300             # despawn without rewards (0 = never)
  invulnerable: true                 # no damage from fire, fall etc.
  llama:
    carpet: true
    carpet-type: RAINBOW             # RAINBOW (cycling) or a carpet material, e.g. RED_CARPET
  name-visible: false                # true = name tag always visible (overlaps the holograms), false = only when aiming at it
  # llama.color, llama.chest         # (no effect)
  # entity-type                      # only read as a fallback when advanced.entity-type is missing (old configs)

advanced:
  entity-type: LLAMA     # the spawned mob type (see Overview); `mob.entity-type` is only a fallback alias
  random-type: false
  rarity: COMMON         # COMMON, UNCOMMON, RARE, EPIC, LEGENDARY, MYTHIC
  random-rarity: false
```

## Boss bar and countdown

```yaml
bossbar:
  enabled: true
  title: '&d&lPIÑATA &7- &c%health%&7/&c%maxHealth% &fHITS'
  color: PURPLE          # BLUE, GREEN, PINK, PURPLE, RED, WHITE, YELLOW
  style: SEGMENTED_10    # SOLID, SEGMENTED_6, SEGMENTED_10, SEGMENTED_12, SEGMENTED_20
  global: true           # (no effect)

countdown:               # boss bar countdown before an automatic spawn
  enabled: true
  seconds: 10
  title: '&d&lPIÑATA &7in &c%time% &7seconds'
  color: YELLOW
  sound-each-second: BLOCK_NOTE_BLOCK_BIT:0.5:1.0     # SOUND:volume:pitch
  sound-on-spawn: BLOCK_NOTE_BLOCK_PLING:1.0:1.0

spawn-countdown:         # chat countdown during the last seconds of the countdown
  enabled: true
  seconds: 5
  chat-broadcast: true

spawn-title:
  enabled: true
  title: "&d&lPIÑATA!"
  subtitle: "&eA Piñata has appeared! Hit it!"
  fade-in: 10
  stay: 60
  fade-out: 20

spawn-cooldown:          # minimum time between automatic spawns (not for commands)
  enabled: false
  seconds: 300
```

> `%max%` is accepted as an alias of `%maxHealth%` in the boss bar title and the name.

## Visuals

```yaml
visuals:
  glowing: true
  glow-color: RAINBOW              # RAINBOW or a colour name (GOLD, RED, AQUA, …)
  particles:
    enabled: true
    style: SPARKS                  # (no effect)
  sound-on-hit: ENTITY_PLAYER_ATTACK_STRONG
  sound-on-death: ENTITY_GENERIC_EXPLODE
  fireworks-on-death: 3            # 0 = none
  firework-colors: ["YELLOW", "RED", "LIME"]   # colour names or #RRGGBB
  firework-fade-colors: ["WHITE"]
  firework-type: BALL_LARGE        # BALL, BALL_LARGE, BURST, CREEPER, STAR
  firework-flicker: true
  firework-trail: true
  # smooth-rainbow, particle-update-rate, death-beat   # (no effect)

death-messages:          # random message on death
  enabled: false
  messages:
    - "&d%last_hitter% &7has destroyed the Piñata! &e%contributors% &7players participated!"
    - "&dThe Piñata has been defeated after &e%hits% &dhits!"
```

## Hitting

```yaml
hit-engine:
  cooldown: 0.85                 # seconds between hits
  cooldown-per-player: true      # false = one global cooldown
  max-hit-amount: 1              # max hits per swing (see permission below)
  material-whitelist:            # only these items can hit
    enabled: false
    materials: ["STICK", "BLAZE_ROD"]
  recent-voter-restriction:      # only players who voted in the last N minutes
    enabled: false
    minutes: 60
  hit-permission:
    enabled: false
    permission: "votespeed.pinata.hit"
```

Hits per swing: the highest `N` ≤ `max-hit-amount` for which the player has `votespeed.pinata.hitamount.N`
(2–10 are declared; `votespeed.pinata.hitamount.*` grants all). Without such a permission: 1.

## Movement and anti-stuck

```yaml
movement:
  enabled: true              # false = stands still
  speed-multiplier: 1.0
  boundary-radius: 20        # pulled back when farther from its spawn point
  jump-frequency: 1.0
  hit-reactivity: 0.65       # 0 = never dodges, 1 = always
  allow-sprint: true
  idle-duration-min: 0.4     # seconds standing still
  idle-duration-max: 1.0
  direction-change-rate: 1.0

anti-stuck:
  enabled: true
  idle-timeout-seconds: 60   # teleport back to its spawn point after N seconds without hits (0 = off)
  keep-chunk-loaded: true
  # void-teleport, async-chunk-loading, block-collision-recovery   # (no effect)
```

## Abilities

On each hit the abilities are rolled in order; the **first** that succeeds is used.

| Ability | Options | Effect |
|---|---|---|
| `teleport` | `chance`, `radius`, `sound` | teleports away from the attacker |
| `knockback` | `chance`, `force`, `sound` | knocks the attacker back |
| `shoot_up` | `chance`, `sound` | launches the piñata into the air |
| `baby_transform` | `chance`, `sound` | turns into a baby |
| `speed_up` | `chance`, `sound` | short speed burst |
| `invisibility` | `chance`, `duration-min-seconds`, `duration-max-seconds`, `sound`, `particles` (`enabled`, `particle-type`, `particle-amount`, `particle-trail-ticks`) | invisible for a random time |

Every ability has `enabled`. `abilities.multiply`, `abilities.shield` and `invisibility.duration-ticks` are
**(no effect)**.

## Spawn locations

```yaml
spawn-locations:
  mode: RANDOM               # RANDOM or SEQUENTIAL (SEQUENCE is accepted too)
  locations:
    spawn:
      world: world
      x: 0.0
      y: 100.0
      z: 0.0
```

Manage them in game: `/vote admin pinata spawn create|set|del|tp|list <name>` ([Commands](commands.md)).
Automatic spawns (vote counter, VoteParty, money pool, schedules without own locations) need at least one location.

## Money pool

```yaml
money-pool:
  enabled: false
  money-needed: 10000.0
  min-deposit: 10.0
  max-deposit: 5000.0
  player-cooldown-seconds: 60     # between two deposits of the same player
  summon-cooldown-seconds: 300    # between two money-pool piñatas (the pool stays full until then)
```

Players deposit with `/vote pool <amount>` and see the progress with `/vote pool` (permission `votespeed.pool`).
Needs an economy plugin ([Economy](../integrations/economy.md)).

## Scheduled events

```yaml
scheduled-events:
  enabled: false
  events:
    - time: "18:00"                       # HH:mm, server time
      days: [FRIDAY, SATURDAY]            # optional; empty = every day
      locations: [spawn]                  # optional names from spawn-locations
      broadcast-minutes-before: 5         # optional announcement
      broadcast-message: "&dA piñata spawns in 5 minutes!"
```

## Piñata streak

```yaml
pinata-streak:
  enabled: false
  milestones:          # streak → console commands (%player%, %uuid%, %streak%)
    3:
      - "give %player% emerald 1"
```

The streak counts how often the same player destroyed (last hit) piñatas in a row. It ends when somebody else
destroys one.

## Worlds, holograms and damage numbers

```yaml
world-whitelist:          # piñatas only spawn in these worlds – also for commands and the admin GUI
  enabled: false
  worlds: ["world", "world_nether"]

hologram:                 # rainbow title and remaining hits above the piñata
  enabled: true           # false = no holograms (boss bar and name still work)

damage-numbers:           # floating "-1" at the piñata on every hit
  enabled: true
  offset-y: 2.0           # height above the piñata's feet
  duration-ticks: 20      # 20 = 1 second
  animation: true         # float upwards
```

With an active whitelist a spawn in another world is skipped (console message); `/vote admin pinata spawn` and
`summon` then report that the piñata could not be spawned.

> Older files may still contain the sections `pig-hunt`, `party-mode`, `shop` and `leaderboard` and the
> `hologram` options `type`, `background`, `offset-y`, `name-format`, `always-visible`. They never had an effect, were
> removed from the default file and are ignored when present. `/vote admin pinata party` works without any config.
