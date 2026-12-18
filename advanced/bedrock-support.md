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

All other menus – crates, crate editor, piñata admin GUI, history – are chest GUIs for Bedrock players too. Geyser
shows them as normal inventories.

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
