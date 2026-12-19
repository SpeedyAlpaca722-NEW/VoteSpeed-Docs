# Debug Mode and Debug Report

Use the debug mode when votes do not arrive, a site is not matched, or you need to give support the facts about
your setup. It only adds console lines. It does not change how VoteSpeed works.

## Turn debug mode on and off

| Way | Effect |
|---|---|
| `receiver.debug: true` in `config.yml` (proxies: `receiver.debug` in their config) | Active from start; `/vote admin reload` applies a changed value |
| `/vote admin debug` (proxies: `/bvote debug`) | Toggles it at runtime; not saved, the config value wins again after a reload or restart |

Turn it off again when you are done. Debug mode is verbose.

## What you see

Debug lines carry a `[DEBUG]` mark in the console, for example:

```
Vote  | Vote received: player Steve via TopG
Vote  | [DEBUG] Steve: service TopG resolved to TopG, online=true, mode=async
```

With debug mode on you additionally get:

- every incoming vote with protocol, sender address and the raw vote (service name, user name, timestamp),
- how the service name was matched to your `sites.yml` entry, whether the player is online, and the processing mode,
- full stack traces for failed connections and votes,
- details of the Redis sync, security checks, the update check, the bStats start and the proxy player switches.

Normal vote messages (received, processed, duplicate) are always shown, with or without debug mode.

## Debug report

`/vote admin debug report` writes `plugins/VoteSpeed/debug-report.txt` (permission `votespeed.admin`).
Attach the file when you ask for help. It contains:

- versions: VoteSpeed, server software, API, Java, operating system, online mode,
- selected modes (storage type, claims mode, forwarding method, language, vote processing),
- which features and config options are switched on or off,
- the number of active vote sites and the names and versions of the installed plugins.

It does **not** contain player names, IP addresses, server addresses, config contents, tokens, passwords or webhook
URLs. Please still read it once before you share it. The proxies (BungeeCord, Velocity) have no report command; use
`/bvote status` and your `config` values (without the tokens and secrets) for support.

## Secrets are masked

Every console line, debug line and the report pass through a filter that masks Discord webhook URLs, values after
`token`, `secret`, `password`, `api-key` or `authorization`, passwords inside URLs and key blocks. Even so: debug
output of an incoming vote contains the user name and the sender address of the voting site. Do not post raw
console logs of a debug session in public channels.
