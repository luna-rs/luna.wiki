The `data/luna.jsonc` file contains Luna's server settings. Paths are relative to the server's working directory, so start it from the repository root.

`jsonc` means JSON with comments. Keep the existing structure, commas, and quoted property names when editing it. Restart the server after making configuration changes.

## Settings for the first run

Keep `game.serializer` set to `"JsonGameSerializer"`. This saves data locally and doesn't need a database. Under `bots`, set `base_online_count` to `0` while checking your first startup. The shipped value is `1500`, which starts a very different workload from an empty test world.

Make sure `game.port` is free. Its default is `43594`; the client's port must match it. Leave `game.websocket.enabled` set to `false` for a normal desktop-client setup.

The complete first-run steps are on [Gradle Setup](Gradle-Setup).

## Game settings

Here are a few settings you may want to change once the server is running:

| Setting under `game` | What it does |
| --- | --- |
| `runtime_mode` | `PRODUCTION` is the shipped mode. `DEVELOPMENT` enables development/beta behavior and Netty's expensive `PARANOID` leak detection. These are the two values in `LunaRuntime`. |
| `developer_usernames` | Account names that receive developer rights at login, matched without regard to case. Replace the shipped list with the names you intend to administer your own server. |
| `starting_position` | Starting coordinates for a new player without a saved position. The shipped position is `(3182, 3440)`. |
| `experience_multiplier` | Multiplies base experience awards. The shipped value is `5.0`; `1.0` uses the content's base awards. |
| `port` | TCP game port, `43594` by default. |
| `connection_limit` | Maximum simultaneous client connections from one address, `2` by default. |
| `password_strength` | Password verification and BCrypt cost policy. The shipped value is `DEFAULT`. `NONE` disables password verification; it isn't a way to fix a normal login problem. |
| `autosave_minutes` | Interval for the autosave script. A value at or below zero disables that periodic save. The shipped value is `60`. |
| `merge_stackable_ground_items` | Whether matching stackable ground items on the same tile should merge. |

The [configuration file](https://github.com/luna-rs/luna/blob/master/data/luna.jsonc) has comments beside the settings. [GameSettings](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/GameSettings.java) and [LunaRuntime](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/LunaRuntime.java) define how the game reads them.

## Saving data

The serializer is the code that loads and saves account data. Set its simple class name under `game.serializer`:

* `JsonGameSerializer` saves human players in `data/game/saved_players` and bots in `data/game/bots/saved_bots`. These directories are created automatically.
* `SqlGameSerializer` uses MySQL through the world's connection pool. See [SQL Configuration](SQL-Configuration) for the current schema limitation before choosing it.
* `PassiveGameSerializer` doesn't load or save account data. It isn't the recommended setup path: the current economy startup takes the SQL path for every non-JSON serializer, while passive mode has no SQL pool.

The old names ending in `PlayerSerializer` no longer apply. The current classes are in [io.luna.game.persistence](https://github.com/luna-rs/luna/tree/master/src/main/java/io/luna/game/persistence). Changing serializers doesn't migrate existing saves between formats.

## Bots and other settings

`bots.base_online_count` controls the baseline population the scheduler aims for. It isn't a fixed population: the scheduler applies its online multiplier and login/logout schedules. A value below `1` stops automatic scheduling. After your first successful run, try a small positive value and increase it based on the behavior and load you observe.

The other `bots` settings control login and break ranges, generated traits, looting, and merchant stock. The `skills` section contains content-specific tuning. The `economy` section controls guide-price movement and update intervals. Keep these at their defaults until you're working on those systems.

The `database` section is used by SQL persistence. It doesn't need to be configured for `JsonGameSerializer`. The `logging` section controls log level, formatting, and console/file output; file logs go under `data/logs`.

There is no `plugin_gui` setting in the current configuration. Current plugin loading is explained under [Writing Plugins](Writing-Plugins).

## Optional browser connections

The `game.websocket` section enables a separate browser transport into the same world. It uses its own port and upgrade path, validates allowed website origins, and can use a trusted proxy's client-address header. The desktop TCP listener remains available.

The listener doesn't manage TLS certificates. A public HTTPS client needs a suitable WSS/TLS proxy. You don't need any of this for the first desktop-client run. Follow the [WebSocket package setup notes](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/websocket/package-info.java) when configuring that transport.

***
[Continue to events.](Events)
