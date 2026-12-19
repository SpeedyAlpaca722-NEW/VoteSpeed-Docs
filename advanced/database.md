# Database (SQLite / MySQL)

VoteSpeed stores votes, statistics, points, vote claims, virtual keys, crate openings, crate claims, history and
milestones in a database. Tables are created automatically.

See [Backups](../features/backup.md) for backups, restoring and moving between SQLite and MySQL.

## SQLite (default)

```yaml
# config.yml
storage:
  type: sqlite
  sqlite:
    file: "votes.db"      # in the plugin folder
```

Needs no setup. Good for a single server.

## MySQL / MariaDB

Needed when several servers share data (network with [vote claims](../features/vote-claims.md), shared top lists,
gamemodes – see [Proxy Setup](proxy-setup.md#shared-database-and-gamemodes)).

```yaml
storage:
  type: mysql
  mysql:
    host: "localhost"
    port: 3306
    database: "votespeed"
    username: "votespeed"
    password: "…"
```

1. Create the database and a user:
   ```sql
   CREATE DATABASE votespeed;
   CREATE USER 'votespeed'@'%' IDENTIFIED BY 'a-secure-password';
   GRANT ALL PRIVILEGES ON votespeed.* TO 'votespeed'@'%';
   ```
2. Enter the data in `config.yml` on **every** server that should share it.
3. Restart the servers. `/vote admin reload` does not switch the database.

Connection details (fixed): HikariCP pool with up to 10 connections, `useSSL=false`, connect timeout 5 s.

## Cache

```yaml
cache:
  enabled: true
  expiry-seconds: 60
```

Player data (votes, streak, points) is kept in memory for this time to reduce queries.

**Several servers on one MySQL:** the cache is per server, so a server can *show* values that another server changed
up to `expiry-seconds` late. Saving is safe: VoteSpeed only writes the fields that this server changed since it loaded
the player (counters such as votes and points as additions, e.g. `points = points + 1`), so older cached values do not
overwrite changes made by another server. After saving, the cached copy is refreshed from the database. If an exact
live view of the data on every server matters (e.g. shop balance checks), set `cache.enabled: false` or a small
`expiry-seconds`.

## If the connection fails

If the database cannot be opened at startup, the console prints the error and VoteSpeed **disables itself**. Check
host, port, user, password and whether the database exists, then restart.

## Switching from SQLite to MySQL

There is no migration tool. When you change `storage.type`, VoteSpeed starts with empty tables in the new database.
Keep `votes.db` as a backup.

## Backups

- SQLite: copy `votes.db` while the server is stopped.
- MySQL: e.g. `mysqldump votespeed > votespeed.sql`.
