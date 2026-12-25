# Crate Files

Every crate is one file in `plugins/VoteSpeed/crates/`, named `<id>.yml`. `crates/starter.yml` is created as an
example on the first start. Create new crates with `/crate admin crate create <id>` or in the
[editor](editor.md); both write the file for you. Reload with `/crate admin reload`.

![A placed crate with its hologram](../assets/img/crate-placed.jpg)

## Identity

```yaml
id: starter
display-name: '&e&lStarter Crate'
enabled: true
```

| Key | Default | Meaning |
|---|---|---|
| `id` | – | Unique id (same as the file name) |
| `display-name` | `&eCrate` | Name in GUIs, messages (`%crate%`) and the default hologram |
| `enabled` | `true` | Disabled crates cannot be opened; their preview needs `votespeed.crate.preview.disabled` |

## Appearance (engine)

```yaml
engine: VANILLA_BLOCK
block-material: CHEST
skull-texture: ''
custom-model-data: 0
model-offset: { x: 0.0, y: 0.0, z: 0.0 }
model-rotation: 0.0
model-rotation-x: 0.0
model-rotation-z: 0.0
model-scale: 0.4
model-engine: { model-id: '' }
better-model: { model-id: '' }
nexo: { block-id: '' }
itemsadder: { block-id: '' }
```

Old files may still contain `model-engine.block-id`, `better-model.block-id`, `nexo.model-id` and
`itemsadder.model-id`; they are ignored.

| `engine` | What is shown at the crate location | Needs |
|---|---|---|
| `VANILLA_BLOCK` (also `BLOCK`, `SKULL`) | the block `block-material`; with `skull-texture` (Base64) a custom player head | – |
| `VANILLA_MODEL` (also `MODEL`) | an item display using `custom-model-data`, positioned with `model-offset`, `model-rotation*`, `model-scale` | resource pack |
| `MODEL_ENGINE` | ModelEngine model `model-engine.model-id` | ModelEngine |
| `BETTER_MODEL` | BetterModel model `better-model.model-id` | BetterModel |
| `NEXO` | Nexo custom block `nexo.block-id` | Nexo |
| `ITEMSADDER` | ItemsAdder custom block `itemsadder.block-id` | ItemsAdder |

## Opening rules

| Key | Default | Meaning |
|---|---|---|
| `key-required` | `true` | `false` = opens without keys |
| `linked-keys` | `[]` | Keys that open this crate ([Keys](keys.md)) |
| `linked-key-quantities` | 1 each | How many of each linked key one opening uses, e.g. `{ starter_key: 2 }` |
| `permission` | `''` | Permission needed to open (empty = none) |
| `open-money-cost` | `0.0` | Fee per opening (needs an economy plugin) |
| `open-cooldown` | `0` | Seconds between two openings per player |
| `max-concurrent-opens` | `50` | Max opening animations of this crate running at the same time on the server |
| `disabled-worlds` | `[]` | Worlds where the crate cannot be opened |
| `cant-open-creative` | `false` | Block opening in creative mode |
| `knockback-strength` | `0.5` | Pushes players back who click without a key (0 = off) |
| `left-click-action` | `PREVIEW` | `OPEN`, `PREVIEW` or `NOTHING` |
| `right-click-action` | `OPEN` | `OPEN`, `PREVIEW` or `NOTHING` |
| `shift-instant-open` | `false` | Sneak + open = no animation |
| `shift-instant-open-all` | `false` | Sneak + open = open with all keys at once (max 500) |
| `simultaneous-openings` | `true` | `false` = while another player's opening animation of this crate is still running, nobody else can start one (message `crate-in-use`) |

Key behaviour per crate:

```yaml
keys:
  accepts-virtual: true     # false = virtual keys are not counted or used for this crate
  accepts-physical: true    # false = physical key items are not counted for this crate
  must-hold-in-hand: false  # the player must hold a key item of this crate
  cant-drop: false          # true = physical key items of this crate cannot be dropped
  starting-amount: 0        # keys of every linked key a player gets on their very first join
```

## Rewards and modes

| Key | Default | Meaning |
|---|---|---|
| `rewards` | – | The rewards ([Rewards](rewards.md)) |
| `reward-mode` | `RANDOM` | `RANDOM` = random by chance, `SELECTIVE` = the player picks one reward in a GUI |
| `max-win-rewards` | `1` | Rewards per opening (RANDOM mode) |
| `rewards-dont-repeat` | `false` | With several rewards per opening, the same reward is not drawn twice |
| `milestone-mode` | `DISABLED` | `DISABLED`, `SEQUENTIAL`, `REPEATING` ([Milestones](opening.md#milestones)) |
| `reroll.enabled` / `reroll.free` | `false` / `0` | Reroll ([Opening](opening.md#reroll)) |
| `reroll.groups` | – | Extra rerolls per permission, e.g. `{ vip.reroll: 2 }` |
| `mass-open.enabled` / `mass-open.tiers` | `false` / `[1,6,12,32,64,100]` | Mass-open GUI ([Opening](opening.md#mass-open)) |

## Messages and commands

| Key | Meaning |
|---|---|
| `broadcast-message` | Sent to everybody for rewards with `broadcast: true` (`%player%`, `%reward%`, `%crate%`) |
| `opening-broadcast` | `true` = also broadcast `broadcast-message` when somebody starts opening |
| `opening-commands` | Commands run when an opening starts |
| `final-message` | Lines sent to the player after the opening |
| `firework-on-win` | Firework at the crate on every win |

## Animation and sounds

| Key | Meaning |
|---|---|
| `open-style` | GUI animation ([Animations](animations.md#gui-opening-styles)) |
| `world-animation` | Optional 3D world animation id; replaces the GUI animation ([Animations](animations.md#world-animations)) |
| `animations.intro/reveal/showcase` | Optional particle animation per phase ([Animations](animations.md#particle-phases)) |
| `idle-effects` | Permanent particle effects at the crate ([Animations](animations.md#idle-effects)) |
| `sounds.cycle/click/stop/no-key` | `enabled`, `sound` (namespaced key, e.g. `entity.player.levelup`), `volume`, `pitch` |
| `animation-visibility` | Who sees the world animation and the particle phases: `INDIVIDUAL` (only the opening player), `ALL` (everybody in the world; world animations: everybody online) or `PROXIMITY` (players within `proximity-distance` blocks plus the opener, default). The GUI animation is always shown to the opening player only |
| `proximity-distance` | Radius in blocks for `PROXIMITY` (default `30`) |

## Hologram and preview item

```yaml
hologram:
  offset: 1.5           # height above the block
  lines:
    - text: '&e&lStarter Crate'
    - text: '&7Right-click to open'
preview-item:
  enabled: false        # floating item above the crate
  offset: { x: 0.0, y: 1.3, z: 0.0 }
```

A line can be a plain string or a map. Map options (all optional): `text`, `type` (`ARMOR_STAND` default or
`TEXT_DISPLAY`), `offset-y`, `visible`, and for text displays `background-color` (`transparent`, a colour name or
`#RRGGBB`), `default-background`, `text-shadow`, `see-through`, `alignment`, `billboard`, `line-width`,
`text-opacity`, `view-range`, `scale-x/y/z`, `rotation-yaw/pitch/roll`, `glow-color`, `brightness-block`,
`brightness-sky`. Without lines the hologram shows the display name.

`hologram.background-color` (crate level, default `transparent`) is the background of every text-display line that has no `background-color` of its own. Old files may contain `hologram.range` and `hologram.update-interval`; they are ignored (set `view-range` per line instead).

All crates use the GUIs from [`crates.yml`](gui-config.md). Old files may contain `menus.*`, `portable` and
`show-guaranteed-in-animation`; these options do not exist any more and are ignored.

## Placing crates

- `/crate admin crate place <id>` – turns the block you look at (max. 5 blocks) into the crate.
- `/crate admin crate give <id>` – gives you a placeable crate item.
- `/crate admin crate remove` – removes the crate you look at.

Placed crates are stored in `crate-locations.yml` (written by the plugin; you normally do not edit it).
