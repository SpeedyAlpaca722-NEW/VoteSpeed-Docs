# PlaceholderAPI & MVdWPlaceholderAPI

VoteSpeed registers its placeholders automatically when one of these plugins is installed – no eCloud download is
needed.

| Plugin | Format |
|---|---|
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | `%votespeed_<id>%` |
| MVdWPlaceholderAPI | `{votespeed_<id>}` – only the fixed ids (no `crate_keys_<key>`, `winner_…` and other dynamic ids) |

The full list is in the [Placeholders Reference](../advanced/placeholders-reference.md).

## Examples

Scoreboard:

```
&7Votes: &6%votespeed_total%
&7Streak: &6%votespeed_streak%
&7Points: &6%votespeed_points%
&7Next vote: &e%votespeed_next_vote_in%
```

Hologram:

```
&6&lVoteParty
&7%votespeed_party_current%&8/&7%votespeed_party_needed%
&a%votespeed_party_progressbar%
```

## Placeholders in chat

Players with `votespeed.chat.placeholders` (default: everyone) can write `%votespeed_…%` in chat, e.g. "I have
%votespeed_total% votes!". Only VoteSpeed placeholders are replaced, never those of other plugins. This needs
PlaceholderAPI.

## Notes

- All placeholders need a player context. Without a player (e.g. a hologram plugin that does not pass the viewer)
  they are empty – except the global crate placeholders (`winner_…`, `server_crate_openings…`, `topopener_…`).
  Most hologram and scoreboard plugins pass the viewing player.
- VoteSpeed's own messages do not replace placeholders of other plugins.
