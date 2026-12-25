# Pouches

A pouch is an item that players open by **right-clicking** it – no crate block and no key needed. Left-click shows
the rewards (preview). Pouches are defined in `plugins/VoteSpeed/crate-pouches.yml`; the example `starter_pouch` is
only created on a fresh install.

![The pouch item, its preview and a finished opening](../assets/img/pouches.png)

```yaml
pouches:
  starter_pouch:
    display-name: '&6&lStarter Pouch'
    enabled: true
    open-chance: 100.0
    open-cooldown: 0
    open-money-cost: 0.0
    permission: ''
    disabled-worlds: []
    shift-instant-open: false
    rewards-dont-repeat: false
    max-win-rewards: 1
    broadcast-message: ''
    open-style: STANDARD
    reward-mode: RANDOM
    milestone-mode: DISABLED
    sounds:
      cycle: { enabled: true, sound: 'block.note_block.hat', volume: 1.0, pitch: 1.0 }
      click: { enabled: true, sound: 'ui.button.click', volume: 1.0, pitch: 1.0 }
      stop:  { enabled: true, sound: 'entity.player.levelup', volume: 1.0, pitch: 1.0 }
    item:
      material: BUNDLE
      display-name: '&6&lStarter Pouch'
      lore:
        - '&7Right-click to open'
    rewards:
      gold:
        chance: 50.0
        display-item: { material: GOLD_INGOT, amount: 8, display-name: '&e8 Gold' }
```

| Key | Default | Meaning |
|---|---|---|
| `display-name` | `&dPouch` | Name in messages |
| `enabled` | `true` | Disabled pouches cannot be opened |
| `open-chance` | `100.0` | Chance (%) that the pouch gives anything. On a miss the pouch is used up and the player gets the `pouch-dud` message. Below 100 % the chance is shown in the item lore. |
| `open-cooldown` | `0` | Seconds between two pouch openings per player |
| `open-money-cost` | `0.0` | Fee per opening (needs an economy plugin) |
| `permission` | `''` | Permission needed to open |
| `disabled-worlds` | `[]` | Worlds where it cannot be opened |
| `shift-instant-open` | `false` | Sneak + right-click = no animation |
| `max-win-rewards` | `1` | Rewards per opening |
| `rewards-dont-repeat` | `false` | No duplicate reward within one opening |
| `broadcast-message` | `''` | Broadcast for rewards with `broadcast: true` (`%player%`, `%reward%`, `%crate%`) |
| `open-style` | `STANDARD` | GUI style ([Animations](animations.md#gui-opening-styles)); `INSTANT` = no animation |
| `reward-mode` | `RANDOM` | Only `RANDOM` can be opened. A pouch set to `SELECTIVE` is refused (not used up). |
| `milestone-mode` | `DISABLED` | Same as crates ([Milestones](opening.md#milestones)), counted per pouch |
| `sounds` | – | `cycle`, `click`, `stop` |
| `item` | – | The pouch item: `material`, `display-name`, `lore`, `model-data`, `enchants`, `flags`, `serialized-item` |
| `rewards` | – | Same format as crate rewards ([Rewards](rewards.md)) |

## Giving pouches

```
/crate admin pouch give <id> [player|all] [amount]   # without a player: to yourself
/crate admin pouch create <id>                       # new pouch, then edit it in the editor
/crate admin pouch delete <id>
/crate admin pouch reward give <pouch> <reward> <player>
```

If the player is offline or the inventory is full, the pouch goes to the claim queue (`/crate claim`). `all` means all
online players.

## Notes

- One pouch is used per click (a stack is reduced by one).
- During an animation no second pouch can be opened.
- If the player disconnects during the animation, the rewards are stored as claims.
- Players without `votespeed.pouch.preview.disabled` cannot preview disabled pouches.
- Pouch wins appear in the history and (if enabled for the pouch in `crate-winners.yml`) in the winners list.
