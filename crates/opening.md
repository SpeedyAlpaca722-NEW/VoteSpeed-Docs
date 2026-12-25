# Opening, Reroll & Mass-Open

## What happens on a click

Left/right click on a crate runs the action from `left-click-action` / `right-click-action` (`OPEN`, `PREVIEW`,
`NOTHING`). An `OPEN` goes through these checks:

1. crate system enabled (`crates.yml`) and crate `enabled`
2. world not in `disabled-worlds`
3. not in creative mode if `cant-open-creative: true`
4. crate `permission`
5. personal `open-cooldown`
6. `keys.must-hold-in-hand`: a key item of the crate in the main hand
7. enough keys (`key-required`) – otherwise knockback, `no-key` sound and message
8. enough money for `open-money-cost`
9. `max-concurrent-opens` not reached

Then, in this order:

| Situation | Result |
|---|---|
| `shift-instant-open-all` and sneaking | opens with all keys at once (max 500) |
| `shift-instant-open` and sneaking | one opening without animation |
| `reward-mode: SELECTIVE` | the selective GUI opens – the player picks a reward ([below](#selective-crates)) |
| `mass-open.enabled` | the mass-open GUI opens ([below](#mass-open)) |
| otherwise | one opening with the configured animation |

The fee is charged directly before the opening (never when a GUI is only opened and closed). If an opening fails
after the fee was charged, the fee and keys are refunded. All fees go through one service, so every opening path
charges exactly once.

Rewards are delivered after the animation. If the player disconnects or the inventory is full, the reward is stored
as a crate claim and delivered on the next join or via `/crate claim`.

## Preview

![The preview with the rarity of a reward](../assets/img/crate-preview.jpg)

`/crate preview <id>` or the preview click shows all rewards with their chance and rarity. Players need
`votespeed.crate.preview.disabled` to preview disabled crates.

## Selective crates

With `reward-mode: SELECTIVE` the player chooses the reward in a GUI. Each reward costs its `required-keys`
(default 1). Fees, cooldown, win limits and alternatives apply as usual.

## Several rewards per opening

`max-win-rewards: 3` draws three rewards per opening (RANDOM mode). With `rewards-dont-repeat: true` the same reward
cannot be drawn twice in one opening.

## Reroll

```yaml
reroll:
  enabled: true
  free: 3
  groups:
    votespeed.reroll.vip: 2     # +2 rerolls for players with this permission
```

After an opening the reroll GUI shows the reward with **Claim** and **Reroll**. A reroll draws a new reward without
using a key (but it counts towards win limits).

Rerolls are a **per-player budget per crate**: `free` + all matching `groups` + rerolls given by admins − rerolls
used. The budget does not refill by itself. Give extra rerolls with

```
/crate admin reroll give <crate> <player> [amount]
```

## Mass-open

```yaml
mass-open:
  enabled: true
  tiers: [1, 6, 12, 32, 64, 100]
```

The mass-open GUI shows up to 7 tier buttons. A tier opens that many crates in one go; the fee is
`open-money-cost × amount`, charged once. Each opening still plays the opening animation, one after the other.

- If the **last** tier is 100 or more, it becomes **Open All**: it opens all available keys (max 500).
- Permissions: the first tier is always usable. The other tiers need `votespeed.crate.massopen.<N>`, where `N` is the
  tier's position in the list counted from 0 (in the example: `…massopen.1` for 6, `…massopen.5` for 100), or
  `votespeed.crate.massopen.*` for all (default: OP).

## Milestones

Guaranteed rewards after a number of openings of a crate (per player).

```yaml
milestone-mode: SEQUENTIAL   # DISABLED, SEQUENTIAL or REPEATING
rewards:
  golden_chest:
    milestone-openings: 50
    milestone-chance: 0      # 0 = always; e.g. 50 = only a 50 % chance at the milestone
    ...
```

| Mode | When the milestone reward is given |
|---|---|
| `DISABLED` | never |
| `SEQUENTIAL` | once, exactly at opening number `milestone-openings` |
| `REPEATING` | every `milestone-openings` openings (50, 100, 150, …) |

Rewards with `milestone-openings` > 0 are only given as milestones, never in the normal draw.

Placeholders: `%votespeed_crate_milestone_remaining_<crate>%`, `…_reward_<crate>%`, `…_progress_<crate>%`
(e.g. `37/50`), `…_bar_<crate>%`. The opening counter can also be shown in crate lore, see
[History & Winners](history-and-winners.md#opening-counter).
