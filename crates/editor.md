# In-Game Editor

```
/crate admin editor
```

![The in-game crate editor](../assets/img/crate-editor.png)

Permission: `votespeed.admin`. Players only. Every change is written to the YAML files immediately; you do not need
to edit files by hand. Each button explains its clicks in its lore (left/right/shift-click, ±1/±10 etc.).

## Main menu

| Button | Opens |
|---|---|
| **Crates** | list of all crates → crate editor |
| **Keys** | list of all keys → key editor |
| **Rarities** | list of rarities → rarity editor (name, percentage, sync, on/off) |
| **Pouches** | list of pouches → pouch editor |
| **Locations** | placed crates per crate; click a location to teleport, remove locations |
| **Reload** | same as `/crate admin reload` |

## Crate editor

Creating a crate with the button in the crate list asks for the type **Random** or **Selective**
(`/crate admin crate create <id>` creates an empty Random crate). The crate editor then covers:

- on/off, display name (chat input), crate material (material picker)
- visual engine (vanilla block/model, ModelEngine, BetterModel, Nexo, ItemsAdder) with model settings
- key required, linked keys with quantities (left +1, right −1, shift ±10)
- reward mode, max win rewards, milestone mode
- **Rewards** (see below)
- hologram lines (text, type, visibility, background, shadow, alignment, billboard, scale, rotation …) and offset
- permission, open cooldown, money cost, knockback
- broadcast, mass-open, rerolls, Shift-instant-open, block creative, preview item
- disabled worlds, left/right click action
- **Animation settings**: GUI opening style (grouped by category with descriptions), world animation, particle phases
- **Particle effects**: idle effects with shape, particle and colour pickers

## Reward editor

- **Add reward**: creates a new reward and opens it.
- In the reward: put an item from your inventory into the item slot – the exact item (incl. NBT/components) becomes
  the reward. Click the item to rename it or take a copy.
- Change chance, rarity (picker), broadcast, virtual, win limits, alternative reward, win commands (text list with
  chat input), milestone openings/chance, required keys (selective).
- In the reward list: shift-click = quick-edit the chance; **delete** = shift + right-click twice within 3 seconds.
- The list header shows the total weight; each reward shows its weight as a percentage.

## Key editor

Display name, virtual/physical, glowing, linked crates ("Used in Crates"), enabled, priority, rarity and the
**key material** (material picker or an item from your inventory; name and lore as text lists). Priority and rarity
are saved but have no effect in the game.

## Pouch editor

Display name, item material and lore, success chance (`open-chance`), cooldown, cost, permission, disabled worlds,
Shift-instant-open, max win rewards, no duplicate rewards, broadcast, opening animation, milestone mode and rewards.

## Text input

Name and text fields use chat input: type the new value in chat, or `cancel` to abort (times out after 60 seconds). Lore/line lists show each line with its colours;
an empty line deletes the entry.
