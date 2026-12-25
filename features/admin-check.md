# Health Check

`/vote admin check` (permission `votespeed.admin`) checks in a few seconds whether voting can work and tells you what to fix.
It only reads. It sends no vote, changes no data and shows no tokens, passwords or keys.

![Part of the output of /vote admin check](../assets/img/admin-check.jpg)

## What is checked

| Area | What you get |
|------|--------------|
| Receiver | Is it listening, on which port (and whether that is not the configured one), is `receiver.host` local only, is a token still `CHANGE_ME`. On a backend behind a proxy (`receiver.port: -1` with `forwarding.method: pluginMessaging`) the missing receiver is shown as information, not as an error. |
| Local test | VoteSpeed connects to its own receiver over loopback and reads the Votifier greeting. No vote is sent. |
| Traffic | Votes received and rejected since the last start, and how long ago the last one was |
| Sites | No sites, no `voteUrl`, duplicate `serviceName`, `cooldown-hours` of 0 |
| Unknown names | Votes that arrived under a name that is not in `sites.yml` (their cooldown is not tracked) |
| Database | Type, read test with timing, `claims.mode: claim` on SQLite |
| Backups | Enabled, age of the newest backup |
| Other | Invalid `timezone`, `[money]` rewards without an economy plugin, `forwarding` without a secret |

If votes arrived under a service name that is not in `sites.yml`, the check also writes ready-made entries to
`suggested-sites.yml` in the plugin folder. Copy the ones you want into `sites.yml` and enter the vote link.
`sites.yml` itself is never changed.

Each line is marked `[OK]`, `[INFO]`, `[WARN]` or `[FAIL]` and says what to do. `[FAIL]` means voting does not work until it is fixed.

## What it cannot check

The local test shows that the receiver answers on this machine. Whether the port is reachable **from the internet**
(firewall, port forwarding, host panel) can only be checked from outside, for example with an online port checker.
VoteSpeed deliberately sends nothing to third-party servers to test this.

The counters and the list of unknown names start from zero at every server start.
