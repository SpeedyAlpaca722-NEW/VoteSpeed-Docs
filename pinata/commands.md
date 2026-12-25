# Pinata Commands

All admin commands need `votespeed.admin.pinata` (included in `votespeed.admin`, default: OP). They only work when
the pinata system is active: it is started at server start if `pinata.yml` has `enabled: true`. After switching
`enabled` from `false` to `true`, **restart** the server.

![The admin GUI (/vote admin pinata gui)](../assets/img/pinata-admin-gui.jpg)

| Command | Description |
|---|---|
| `/vote admin pinata` / `… help` | Help |
| `/vote admin pinata gui` | Admin GUI: spawn, spawn at location, status, toggle auto-summon, reset cooldown, kill all (with confirmation), reload, statistics, last piñata, spawn locations |
| `/vote admin pinata spawn` | Spawn one piñata at your position |
| `/vote admin pinata spawn <location>` | Spawn at a saved spawn location |
| `/vote admin pinata spawn create <name>` | Save your position as a new spawn location |
| `/vote admin pinata spawn set <name>` | Move an existing spawn location to your position |
| `/vote admin pinata spawn tp <name>` | Teleport to a spawn location (aliases `teleport`, `goto`) |
| `/vote admin pinata spawn del <name>` | Delete a spawn location (aliases `delete`, `remove`) |
| `/vote admin pinata spawn list` | List spawn locations |
| `/vote admin pinata summon [amount]` | Spawn several piñatas at your position |
| `/vote admin pinata party [count]` | Spawn several piñatas (default 3) at random spawn locations; ignores `max-concurrent` |
| `/vote admin pinata kill [all\|<uuid>]` | Remove all or one piñata (no rewards) |
| `/vote admin pinata status` | Active piñatas, vote counter, money pool |
| `/vote admin pinata type <type>` | Set `advanced.entity-type` (saved) |
| `/vote admin pinata rarity <rarity>` | Set `advanced.rarity` (saved) |
| `/vote admin pinata autosummon` | Toggle `auto-summon.enabled` (saved) |
| `/vote admin pinata cooldown [reset]` | Show or reset the automatic spawn cooldown |
| `/vote admin pinata top` | Top 10 piñata destroyers |
| `/vote admin pinata reload` | Reload `pinata.yml` |

Spawning by command does not need a countdown and ignores `spawn-cooldown`.

## Player commands and permissions

| Command / permission | Description |
|---|---|
| `/vote pool` | Show the money pool progress (`votespeed.pool`, default everyone) |
| `/vote pool <amount>` | Deposit money into the pool |
| `votespeed.pinata.hit` | Needed to hit only if `hit-engine.hit-permission.enabled: true` (default everyone) |
| `votespeed.pinata.hitamount.<2-10>` / `.*` | More hits per swing, up to `hit-engine.max-hit-amount` (default nobody) |
