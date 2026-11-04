## The plugin won't load

Start with the first error in the console. Later errors may just be consequences of that one.

If Luna says a script has no valid `info.plugin.kts`, check its package declaration and directory. Every content script must belong to an information script's package tree. The information script must use that exact filename and call `plugin { ... }`. A `plugin.toml` file doesn't satisfy the current loader.

If metadata is missing, check that the information script imports `api.plugin.dsl.plugin` and supplies `name` and `description`. If Luna rejects a nested plugin, move it to a separate package tree rather than putting a second information script inside an existing plugin.

The checks are in [`PluginBootstrap`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/plugin/PluginBootstrap.java) and [`PluginBuilder`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/plugin/dsl/PluginBuilder.kt).

## The compiler can't find an API

Check the current imports and use an existing script as a reference. `api.predef.*` doesn't include every extension or builder.

Older wiki examples used `terminate()`, `on(...).condition`, `Attr<Int>("key")`, `Stopwatch("key")`, `shop { ... }`, and `lootTable { ... }`. Those examples don't match the current API. Use [Events](Events) and [Plugin API](Plugin-API) for their current equivalents.

Startup event classes are nested in `ServerStateChangedEvent`; for example, import `io.luna.game.event.impl.ServerStateChangedEvent.ServerLaunchEvent`.

## The same action happens twice

Check for two handlers using the same command, item, NPC, object, or button key. The current matcher allows several handlers for one key and executes them all. It doesn't throw the old wiki's `DuplicateMatchException` or stop after the first match.

There can only be one `HIGH` handler for each event type. Don't add another `HIGH` login handler alongside the engine's existing one. Plain `on(LoginEvent::class) { ... }` uses `LOW` and is suitable for an extra welcome message.

## I changed a script, but nothing changed

Stop the running server and restart it using the Gradle wrapper from the checkout you changed. The scripts are compiled classes, so editing a loose `.kts` file doesn't change an already running server.

Don't rely on the old plugin GUI or an assumed hot-reload command. The documented workflow is build and restart.

## A handler fails or stalls the game

Read the script name, package, and underlying exception in the log. Many handler failures are wrapped as `ScriptExecutionException` so Luna can report their origin; a failure may prevent later handlers for that event from running.

Gameplay handlers normally run on the game thread. Don't put blocking network calls, sleeps, or expensive loops in them. If asynchronous work needs to change game state afterward, schedule that change through `GameService.sync()`.

***
[Return to the plugin guide.](Writing-Plugins)
