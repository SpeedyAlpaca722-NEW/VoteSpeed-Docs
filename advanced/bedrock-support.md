# Bedrock Support (Geyser / Floodgate)

Bedrock players (via [Geyser](https://geysermc.org/)) get native Bedrock **forms** instead of chest GUIs for the most
important menus.

![The vote form for Bedrock players](../assets/img/bedrock-form.png)

## Requirements

- Geyser (on the server or the proxy)
- **[Floodgate](https://wiki.geysermc.org/floodgate/) on the backend server** – the forms are sent through the
  Floodgate API. Without Floodgate's form classes on the server, Bedrock players see the normal chest GUIs.

```yaml
# config.yml
bedrock-forms:
  enabled: true
  shop-confirm-dialog: true   # ask before a shop purchase
```

## Which menus are forms

| Command | Bedrock form |
|---|---|
| `/vote` (with `open-gui`) and `/vote gui` | stats from the info item, lootbag preview, one button per vote site (sends the link to chat), claim button if enabled |
| `/vote shop` | point balance, one button per item, confirm dialog (`shop-confirm-dialog`) |
| `/vote milestones` | list of milestones, claimable ones can be claimed |
| `/crate` | one button per crate with keys and mode; a click opens the preview |
| crate and pouch preview | rewards with rarity, chance and limits as text (first 40), back and close buttons |
| `/crate keys` | all your keys as a text list |
| `/crate claim` | one button per open claim, "claim all" with a confirmation |
| `/crate history` | page text with previous/next, crate filter; admins open an entry for details and can copy it |
| `/crate winners` | page text with previous/next and filters for period, rarity and source |
| mass open | one button per amount plus "open all", with the status (not enough keys, cost) |
| reroll | keep the reward or roll again (closing the form keeps the reward) |
| selective crates | one button per reward with the key cost, paged |

Not forms: the crate editor and the piñata admin GUI (admin menus), and the crate opening animations. Geyser shows
those as normal inventories. Hex colours in names become grey in forms because Bedrock has no hex colours.

## Detection

A player counts as Bedrock player if one of these is true:

1. the name starts with `.` or `*` (Floodgate's default prefix),
2. the UUID starts with `00000000-0000-0000-0009-`,
3. the Floodgate API says so.

## Texts

The forms use the texts of `gui.yml` / `shop.yml` / `milestones.yml` and the `bedrock-…` keys in the language file
(e.g. `bedrock-shop-confirm-title`, `bedrock-shop-price-points`). `&` colour codes are converted automatically.

## Troubleshooting

| Problem | Check |
|---|---|
| Bedrock players get chest GUIs | Floodgate installed on this backend? `bedrock-forms.enabled: true`? Console at startup shows whether Bedrock forms are active. |
| Nothing opens for a Bedrock player, console showed "Bedrock forms active (name prefix/UUID detection)" | The form classes are present (e.g. Geyser on the same server) but the Floodgate API is not – forms cannot be sent. Install Floodgate on this server or set `bedrock-forms.enabled: false`. |
