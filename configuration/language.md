# Language Files

All texts players see – messages, GUI titles, button names and lore, help pages – are in the language files.

```yaml
# config.yml
language: en    # en or de
```

**Location:** `plugins/VoteSpeed/lang/en.yml` and `lang/de.yml`. Apply changes with `/vote admin reload`.

## How the files are loaded

- The file for the selected language is created on first use.
- When it is loaded, the defaults from the plugin JAR are loaded first and your file is applied on top. **Keys
  missing in your file automatically use the current default text** – after an update new messages work without
  editing your file.
- To change a text, change only that key. To reset a text, delete the key from your file.
- To hide a message, set it to `""` (works for most messages, e.g. `vote-broadcast`).

## Your own language

1. Copy `lang/en.yml` to e.g. `lang/fr.yml`.
2. Translate the texts.
3. Set `language: fr` and run `/vote admin reload`.

For a language that is not shipped, there are no built-in defaults – keep all keys in your file. Console output
supports only `en` and `de` (other values fall back to English).

## Colours and formatting

Every text supports:

| Format | Example |
|---|---|
| Legacy codes | `&a`, `&l`, `&r` |
| Hex colours | `&#FF8800` |
| MiniMessage | `<gradient:gold:yellow>Vote!</gradient>`, `<bold>` |

`prefix` (default `&8[&bVoteSpeed&8] `) is put in front of most chat messages.

## Placeholders

Each message has its own placeholders in `%…%` (for example `%player%`, `%service%`, `%count%`); the default text
shows which ones it uses. With PlaceholderAPI installed and `votespeed.chat.placeholders`, VoteSpeed placeholders
can also be used in chat ([PlaceholderAPI](../integrations/placeholderapi.md)).

## Where to find a text

The keys are grouped by feature and named after it, e.g. `vote-…`, `gui-…`, `shop-…`, `milestone-…`,
`voteparty-…`, `crate-…`, `pouch-…`, `editor-…`, `pinata-…`, `bedrock-…`. Search the file for a word of the text
you want to change.

## Proxy language files

BungeeCord and Velocity have their own `lang/en.yml` and `lang/de.yml` in the proxy plugin folder
([Proxy Setup](../advanced/proxy-setup.md)).
