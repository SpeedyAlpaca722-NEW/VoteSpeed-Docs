# Animations & Effects

A crate can use three kinds of visuals. They are set per crate (in the file or in the [editor](editor.md)).

![The world animation Volcanic Eruption](../assets/img/crate-animation.jpg)

| Kind | Key | Where it plays |
|---|---|---|
| GUI opening style | `open-style` | in an inventory GUI |
| World animation | `world-animation` | in the world, at the crate |
| Particle phases | `animations.intro/reveal/showcase` | particles at the crate, together with the GUI style |
| Idle effects | `idle-effects` | permanent particles around the crate |

## Order of precedence

1. If `world-animation` is set to a known id, the world animation plays and **replaces** the GUI style and the
   particle phases for that opening.
2. Otherwise the GUI style from `open-style` plays. Particle phases (if configured) run at the crate at the same time.
3. `open-style: INSTANT` gives the reward immediately; particle phases still play.

World animations are used for normal single openings and rerolls. Mass-open, Shift-instant-open and selective
crates use the GUI/instant paths. If the player disconnects during any animation, the already drawn reward is put
into the claim queue.

## GUI opening styles

![The opening style SCROLL](../assets/img/crate-opening-gui.jpg)

`open-style` accepts one of these 33 styles:

`STANDARD`, `SCROLL`, `HIGHLIGHT`, `GRID_PICK`, `SLOT_MACHINE`, `ROULETTE`, `WHEEL`, `SHUFFLE`, `CARD_PICK`,
`SNAKE_PICK`, `ZIGZAG`, `BORDER_RUN`, `CROSS_PICK`, `X_PICK`, `PULSE`, `FALLING_ITEMS`, `IMPLOSION`, `EXPLOSION`,
`ELIMINATION`, `TOURNAMENT`, `CURTAIN_REVEAL`, `SHUTTER_REVEAL`, `HEART_RUN`, `LIGHTNING_STRIKE`, `DNA_HELIX`,
`PUZZLE_ASSEMBLE`, `COMPASS_SPIN`, `MATRIX_RAIN`, `COUNTDOWN_REVEAL`, `MIRROR_SPLIT`, `SPIRAL_GRID`,
`CHECKERBOARD`, `INSTANT`

Old names are still accepted and converted (a console note is printed): `CSGO` → `SCROLL`,
`COSMIC_PICK` → `GRID_PICK`, `CASINO` → `SLOT_MACHINE`, `QUICK` → `INSTANT`. The former names `QUAD_CHEST`,
`PORTABLE`, `WONDER`, `ROUND`, `ROUND2`, `PYRAMID`, `DISPLAY`, `CONTRABAND`, `REVEAL`, `SPLIT`, `AIRSTRIKE`,
`BREAKOUT`, `METEOR_SHOWER`, `KNIGHT`, `MINION`, `YIN_YANG` become `SCROLL` (several of them exist as
world animations now – see below).

Pouches use the same styles.

## World animations

![World animations in the editor](../assets/img/animation-picker.png)

```yaml
world-animation: BLACK_HOLE
```

82 animations built from display entities, particles and sounds at the crate:

`AIR_STRIKE`, `ALCHEMY`, `ARCHER`, `ASTEROID_FIELD`, `BAT_SWARM`, `BLACK_HOLE`, `BREAKOUT`, `CAKE`, `CANDY_RAIN`,
`CARD_FLIP`, `CASINO_ROULETTE`, `CHESS_BATTLE`, `CONTRABAND`, `COSMIC`, `CRATE_EXPLOSION`, `DICE_TOWER`,
`DISPLAY_PEDESTAL`, `DNA_HELIX`, `DRAGON_FLIGHT`, `DRAGON_NEST`, `DRAGON_SUMMONING`, `EARTHQUAKE`,
`ENERGY_IMPACT`, `FACTORY_CONVEYOR`, `FAIRY_RING`, `FIREWORKS`, `FIVE_REEL_CASINO`, `FLOWER_BLOOM`, `FORGE`,
`GALAXY`, `GALAXY_FORMATION`, `GARDEN_PARADISE`, `GIANT_FIST`, `GIFT_BOX`, `GLITCH`, `GOLDEN_TICKET`,
`GRAVEYARD`, `HAUNTED`, `HEIST`, `ITEM_VORTEX`, `KNIGHT`, `LASER_CUTTER`, `LIGHTNING_STRIKE`, `LUCKY_SEVEN`,
`MAGNET`, `MATRIX_RAIN`, `METEOR_RAIN`, `METEOR_SHOWER`, `MINION`, `MIRROR`, `MIRROR_DIMENSION`, `NEBULA`,
`OCEAN_TSUNAMI`, `PHOENIX_REBIRTH`, `PINATA`, `PORTAL_RINGS`, `PRESENT_PILE`, `PYRAMID`, `QUICK`, `RAINBOW`,
`ROBOT_ARM`, `ROUND`, `ROUND2`, `SLOT_MACHINE`, `SNOWMAN`, `SPIRAL_ASCENT`, `SPLIT`, `SPOTLIGHT`,
`STARGATE_PORTAL`, `STORM`, `SUPERNOVA`, `TIME_WARP`, `TORNADO_ITEMS`, `TREASURE_CHEST`,
`TRIPLE_HORIZONTAL_SLOT`, `TRIPLE_VERTICAL_SLOT`, `TROPHY`, `UFO`, `VOLCANIC_ERUPTION`, `WATER_GEYSER`,
`WIZARD`, `YIN_YANG`

An unknown id is ignored (the GUI style is used). The editor's "World animation" menu lists all ids and lets you
remove the setting again. World animations run on Paper, Spigot and Folia.

## Particle phases

```yaml
animations:
  intro:
    type: INTRO_SHOCKWAVE
  reveal:
    type: REVEAL_GALAXY
  showcase:
    type: SHOWCASE_SUPERNOVA
```

| Phase | Types |
|---|---|
| `intro` | `INTRO_STANDARD`, `INTRO_SHATTER`, `INTRO_BOLT`, `INTRO_KEY_TURN`, `INTRO_INFERNO`, `INTRO_METEOR`, `INTRO_SHOCKWAVE`, `INTRO_HEART_VORTEX`, `INTRO_PRISM`, `INTRO_FROG_SMASH`, `INTRO_RIDER_CHARGE` |
| `reveal` | `REVEAL_BOUNCE`, `REVEAL_TORNADO`, `REVEAL_FLAME_RING`, `REVEAL_COMPRESS`, `REVEAL_SPINNING_HEAD`, `REVEAL_SCROLL`, `REVEAL_VOID_PULL`, `REVEAL_ORBIT`, `REVEAL_STARBURST`, `REVEAL_GALAXY`, `REVEAL_BLACKHOLE` |
| `showcase` | `SHOWCASE_STANDARD`, `SHOWCASE_HELIX`, `SHOWCASE_SMOKE`, `SHOWCASE_FLAME_SPIRAL`, `SHOWCASE_DROP`, `SHOWCASE_ROCKET`, `SHOWCASE_SUPERNOVA` |

Each phase is optional. Who sees the particles is set by `animation-visibility` and `proximity-distance` ([Crate Files](crate-files.md#animation-and-sounds)). Old files may contain a `settings:` section under a phase; it is ignored.

## Idle effects

Permanent particles around a placed crate:

```yaml
idle-effects:
  - 'HELIX{FLAME;;0;0.5;0;0;0.8;2}'
  - 'CIRCLE{DUST;#FFD700;0;1.2;0;0;1.0;1}'
```

Format: `SHAPE{particle;color;offsetX;offsetY;offsetZ;velocity;radius;amount}`. Only the shape is required;
missing values use defaults. `color` is used for colourable particles such as `DUST` (`#RRGGBB`).

Shapes: `DEFAULT`, `CIRCLE`, `SQUARE`, `DIAMOND`, `STAR`, `HEART`, `DELTOID`, `ASTROID`, `FLOWER`, `QUATREFOIL`,
`NINJA_STAR`, `PENTAGON`, `HEXAGON`, `INFINITY`, `LEMNISCATE`, `ROSE`, `CARDIOID`, `LISSAJOUS`, `SPIRAL`,
`CONICAL_SPIRAL`, `DOUBLE_SPIRAL`, `FIBONACCI_SPIRAL`, `SPHERE`, `HELIX`, `DOUBLE_HELIX`, `DNA_HELIX`,
`CYLINDER`, `CONE`, `TORUS`, `ORBIT`, `PULSE`, `RIPPLE`, `SHOCKWAVE`, `WAVE`, `FOUNTAIN`, `GEYSER`, `RAIN`,
`SNOWFALL`, `TORNADO`, `VORTEX`, `BEACON`, `GALAXY`, `BLACKHOLE`, `PHOENIX`, `DRAGON`, `PORTAL`, `STORM`,
`TSUNAMI`, `VOLCANIC`, `MATRIX`, `AURORA`, `FIREWORK_BURST`, `SONIC_BOOM`, `CYCLONE`, `ASTRO_BURST`, `RAINBOW`,
`ORBIT_ROULETTE`, `SOLAR_SYSTEM`, `ATOM`, `WINGS`, `ENCHANT_RING`, `CHRISTMAS_TREE`, `CANDY_CANE`,
`WITCH_BREW`, `GHOST`, `BAT_WINGS`, `JACK_O_LANTERN`, `SKULL`, `CROWN`, `FLAME_RING`, `ICE_CRYSTAL`, `LIGHTNING`, `METEOR`

The editor has a visual picker for shapes, particles and colours.

## Sounds

```yaml
sounds:
  cycle:  { enabled: true, sound: 'block.note_block.hat', volume: 1.0, pitch: 1.0 }   # each animation step
  click:  { enabled: true, sound: 'ui.button.click', volume: 1.0, pitch: 1.0 }
  stop:   { enabled: true, sound: 'entity.player.levelup', volume: 1.0, pitch: 1.0 }  # reward revealed
  no-key: { enabled: true, sound: 'entity.villager.no', volume: 1.0, pitch: 1.0 }     # clicked without key
```
