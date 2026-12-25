# Rewards & Win Commands

Rewards are defined inside the crate file (`crates/<id>.yml`) under `rewards:` – pouches use exactly the same
format ([Pouches](pouches.md)).

![The rewards of a crate in the editor](../assets/img/crate-rewards-editor.jpg)

```yaml
rewards:
  diamonds:
    chance: 16.0
    rarity: uncommon
    broadcast: false
    virtual: false
    win-limit: 32
    global-win-limit: 0
    required-keys: 1
    milestone-openings: 0
    milestone-chance: 0.0
    win-commands: []
    alternative:
      enabled: true
      reference: bread
    display-item:
      material: DIAMOND
      display-name: '&b6 Diamonds'
      lore:
        - '&7Shiny and useful'
      amount: 6
```

## Options

| Key | Default | Meaning |
|---|---|---|
| `chance` | `100.0` | **Weight**, not a percentage: a reward with 20 is twice as likely as one with 10. Rewards with 0 can only be won as milestone/alternative. |
| `rarity` | `''` | Rarity id from `crate-rarities.yml` (name/colour; optional fixed chance, see below) |
| `display-item` | – | The item shown in previews and animations. Unless `virtual: true`, the player also **receives** it. |
| `win-items` | – | Additional items to give (map of item definitions). Without `display-item` the first win item is shown. |
| `win-commands` | `[]` | Actions/commands run on win ([below](#win-commands)) |
| `virtual` | `false` | `true` = the display item is only shown, not given (use for command rewards) |
| `broadcast` | `false` | Send the crate's `broadcast-message` to everybody when this reward is won |
| `win-limit` | `0` | Max wins per player (0 = unlimited) |
| `global-win-limit` | `0` | Max wins on the whole server (0 = unlimited) |
| `alternative.enabled` / `alternative.reference` | – | When a limit is reached, give the reward with this id instead |
| `alternative.still-drawable` | `true` | `true` = the limited reward stays in the draw (players see it) but the alternative is delivered; `false` = the alternative takes its place in the draw |
| `required-keys` | `1` | Keys used when this reward is chosen in a `SELECTIVE` crate |
| `milestone-openings` | `0` | Makes this a guaranteed milestone reward ([Milestones](opening.md#milestones)); it is then excluded from the normal draw |
| `milestone-chance` | `0.0` | Chance (%) that the milestone actually pays; 0 = always |
| `share-with-online` | `false` | `true` = every other player who is online gets the win commands and items too (no history entry, no win counter); a player with a full inventory gets it as a claim. Not applied when a claim is redeemed |
| `firework` | `false` | `true` = firework at the winner when this reward is won (in addition to the crate option `firework-on-win`) |

Item definitions (`display-item`, entries of `win-items`) support `material`, `display-name`, `lore`, `amount`,
`model-data` (custom model data), `enchants` (list `NAME:LEVEL`, e.g. `MENDING:1`), `flags` (item flags) and
`serialized-item` (a complete item incl. NBT/components – created by the editor when you put a real item in).

Items are given into the inventory; the opening is refused when the inventory has no space. Anything that does not
fit after all is dropped at the player's feet. Items with a win limit get a "won X/Y" line in the lore.

## Win commands

Each line is one action. Tags are not case-sensitive. Lines without a tag are console commands (`*` at the start = run as the player).
The [reward prefixes](../configuration/rewards.md#reward-prefixes) `[money]`, `[luckperms]`, `[tokens]`, `[crate]` and `[phoenixcrate]` work here exactly like in the vote rewards (lowercase, e.g. `[money] 100`).

| Action | Syntax | Example |
|---|---|---|
| Console command | `command` or `[CONSOLE] command` | `[CONSOLE] effect give %player% speed 60 1` |
| Command with target | `[COMMAND] player;command` or `[COMMAND] console;command` | `[COMMAND] player;spawn` |
| Player command | `*command` | `*warp vip` |
| Message | `[MESSAGE] text` | `[MESSAGE] &aYou won %reward%!` |
| Broadcast | `[BROADCAST] text` | `[BROADCAST] &e%player% won the jackpot!` |
| Title | `[TITLE] title;subtitle;fadeIn;stay;fadeOut` | `[TITLE] &6JACKPOT!;&7Enjoy` |
| Action bar | `[ACTION_BAR] text` | `[ACTION_BAR] &a+500 XP` |
| Sound | `[SOUND] sound;volume;pitch` | `[SOUND] entity.player.levelup;1;1.5` |
| Potion | `[POTION] effect;seconds;amplifier` | `[POTION] SPEED;60;1` |
| Experience | `[EXP] amount` | `[EXP] 500` |
| Give item | `[GIVE] MATERIAL [amount]` | `[GIVE] GOLDEN_APPLE 3` |
| Game mode | `[GAMEMODE] mode` | `[GAMEMODE] SURVIVAL` |
| Close inventory | `[CLOSE_INVENTORY]` (or `[GO_BACK]`, same effect) | |
| Delay | `[DELAY] seconds` – all following lines wait | `[DELAY] 2` |

Placeholders: `%player%`, `%crate%` (crate/pouch name), `%reward%` (reward display name). Colours: `&` codes,
`&#RRGGBB` and MiniMessage tags.

`[MENU]` and `[OPEN]` exist as tags but do nothing.

## Rarities

`crate-rarities.yml` (created on the first start):

```yaml
rarities:
  common:    { display-name: '&fCommon',    percentage: 50.0, sync-percentage: false, enabled: true }
  uncommon:  { display-name: '&aUncommon',  percentage: 28.0, sync-percentage: false, enabled: true }
  rare:      { display-name: '&9Rare',      percentage: 14.0, sync-percentage: false, enabled: true }
  epic:      { display-name: '&5Epic',      percentage: 6.0,  sync-percentage: false, enabled: true }
  legendary: { display-name: '&6Legendary', percentage: 2.0,  sync-percentage: false, enabled: true }
```

- `display-name` is shown in previews, history and winners lists.
- `sync-percentage: true` replaces the `chance` of every reward with this rarity by `percentage`.
- Rarities are also used as filters in [`crate-winners.yml`](history-and-winners.md).

## Giving a reward directly

```
/crate admin crate reward give <crate> <reward> <player>
/crate admin pouch reward give <pouch> <reward> <player>
```

Admin-granted wins are recorded in the history with the source `ADMIN` and hidden from the winners list by default.
