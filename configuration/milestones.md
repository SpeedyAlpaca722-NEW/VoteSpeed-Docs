# milestones.yml

`milestones.yml` only controls how milestones **look** in the `/vote milestones` GUI. The milestones themselves
(id, required votes, commands, messages) are defined in `rewards.yml` – see [Milestones](../features/milestones.md).
Reload with `/vote admin reload`.

![The milestones GUI and the tooltip of one milestone](../assets/img/milestones-gui.png)

```yaml
enabled: true                 # false = the milestones GUI is disabled

milestones-gui:
  title: "&6&lᴍɪʟᴇѕᴛᴏɴᴇѕ &8› &#858383ʏᴏᴜʀ ᴘʀᴏɢʀᴇѕѕ"
  size: 27                    # multiple of 9, max 54
  start-slot: 9               # first slot for milestones without an own "slot"
  fill-empty:
    enabled: true
    material: GRAY_STAINED_GLASS_PANE
    name: " "
    custom-model-data: 0
    custom-item: ""
  milestone-item:             # default look of every milestone
    material: BOOK
    custom-model-data: 0
    custom-item: ""
    name: "&e&l%milestone%"
    lore:
      - "&7Required: &6%required_votes% Votes"
      - "&7Progress: &a%current_votes%&7/&e%required_votes%"
      - "%progress_bar%"
      - "&7Remaining: &c%remaining_votes% Votes"
      - "&7Status: %status%"
      - ""
      - "%click_action%"

milestone-items:              # optional look per milestone id (from rewards.yml)
  votes_10:
    material: DIAMOND
    name: "&b&l10 Votes"
  votes_100:
    slot: 13                  # pin to a slot (0-based); -1 or missing = automatic
    material: NETHERITE_INGOT

status-texts:
  claimed: "&a✔ Claimed"
  available: "&e⚡ Click to claim"
  locked: "&c✘ Locked"

progress-bar:
  enabled: true
  length: 20
  filled-color: "&a"
  empty-color: "&7"
  filled-symbol: "█"
  empty-symbol: "█"
```

## Placement

Milestones without a `slot` are placed left to right from `start-slot`, in the order of `rewards.yml`, skipping
slots used by pinned milestones. Fields missing in `milestone-items.<id>` fall back to `milestone-item`.

## Placeholders (name and lore)

| Placeholder | Value |
|---|---|
| `%milestone%` | milestone id |
| `%required_votes%` | votes needed |
| `%current_votes%` | player's total votes |
| `%remaining_votes%` | votes still needed |
| `%status%` | text from `status-texts` |
| `%click_action%` | click hint when claimable |
| `%progress_bar%` | progress bar from `progress-bar` |

`custom-model-data` and `custom-item` (`itemsadder:<namespace:id>`, `oraxen:<id>` or `nexo:<id>`, needs the matching
hook in `config.yml`) are applied. If the custom item cannot be resolved, `material` is used as fallback.
Bedrock players see a form instead of the GUI.
