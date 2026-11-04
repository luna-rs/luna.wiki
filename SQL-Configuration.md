SQL persistence is optional. Use `JsonGameSerializer` to get Luna running without a database.

## What does Luna use?

The current SQL implementation uses **MySQL**, not PostgreSQL. Gradle supplies the MySQL JDBC driver and HikariCP connection pool, so you don't need to add those JARs manually.

When `game.serializer` is `"SqlGameSerializer"`, the world opens a pool for the database named `luna`. The host, port, username, and password come from `database` in `data/luna.jsonc`.

The schema files are in [data/net/sql](https://github.com/luna-rs/luna/tree/master/data/net/sql). `luna.sql` defines the `main`, `skills`, `prices`, and `price_history` tables. Account data includes a JSON payload, with separate skill columns used by the SQL serializer. `user.sql` is a sample user-creation script; it contains a shipped password and grants broad privileges, so review it instead of treating it as your own finished account configuration.

## Current schema limitation

The checked-in `luna.sql` defines `PRIMARY KEY (id)` for the `prices` table, but that table has no `id` column. Its item identifier is `item_id`. An unmodified schema import isn't a working setup path until this is corrected in your database setup.

The schema needs a separate implementation fix. SQL import, account round trips, and economy persistence still need validation against a running MySQL server. Keep JSON persistence for the initial setup; switching the setting alone neither repairs the schema nor migrates JSON saves.

If you're working on SQL support, check the schema against [SqlGameSerializer](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/persistence/SqlGameSerializer.java), [SqlConnectionPool](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/util/SqlConnectionPool.java), and the [economy SQL tasks](https://github.com/luna-rs/luna/tree/master/src/main/java/io/luna/game/model/item/economy) before using it for persistent data.

***
[Return to server configuration.](Server-Configuration)
