## What is an event?

An event is an object that describes something that happened. A player logs in, enters a command, clicks an NPC, or takes damage. The event carries the information a handler needs, such as the player and the command name.

A handler, also called a listener, is a piece of code registered to receive that kind of event. Luna's engine produces events, and Kotlin plugins register many of the handlers that turn them into gameplay.

## A real example: logging in

When a player enters the world, [`Player.onActive()`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/Player.java) posts a `LoginEvent` containing that player.

The existing [`engine/player/login.kts`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/engine/engine/player/login.kts) listens for it with:

```kotlin
on(LoginEvent::class, EventPriority.HIGH) {
```

Among the setup in that handler is:

```kotlin
plr.sendMessage("Welcome to Luna.")
```

These are excerpts from the existing handler. `plr` is the player supplied by the event. The sequence is: the player becomes active, the engine posts `LoginEvent`, the event pipeline calls the registered handler, and the handler sends the welcome message. Other login handlers set up things such as settings and music.

## Registering a handler

A script calls `on(EventClass::class) { ... }` when the plugin loads. That registers the body for later; it doesn't run the body immediately. The script must import `api.predef.*` and the event class it uses.

Functions such as `cmd`, `button`, `npc1`, and `object1` register more specific handlers. For example, `cmd("players")` handles the `CommandEvent` for that command name. See the [complete plugin example](Simple-Plugin-Example) for the files and imports needed to add a command.

The engine calls [`PluginManager.post()`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/plugin/PluginManager.java), which finds the event's pipeline and dispatches it. Subscribe to the concrete event that is emitted; this isn't a walk through all of its parent classes. Custom event classes also need distinct simple class names because the current pipeline registry uses those names as keys.

## When handlers execute

[`EventListenerPipeline`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/event/EventListenerPipeline.java) runs handlers in this order:

1. The single `HIGH` handler, if one exists.
2. `NORMAL` handlers, in registration order.
3. Matching handlers, such as `cmd` or `button`.
4. `LOW` handlers, in registration order.

Plain `on(EventClass::class) { ... }` defaults to `LOW`. `on(...).filter { ... }.then { ... }` registers at `NORMAL`. `HIGH` is used for an event's main/default behavior; a second `HIGH` registration for the same event causes a startup error.

Registration order within a list doesn't make file names or plugin discovery order a dependable way to order different plugins. Keep code that needs a particular sequence together, or choose the appropriate priority.

There is no general `terminate()` or event cancellation method in the current API. A matching or filtered handler doesn't prevent later handlers from running. Returning from a handler only leaves that handler. The old wiki examples that terminated event traversal no longer apply.

Some client actions can be rejected *before* plugin dispatch. For example, [`GameMessageReader`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/msg/GameMessageReader.java) validates input and asks player controllers about `ControllableEvent`s. That is separate from cancelling an already dispatched event.

## Events and the game thread

Posting an event calls its handlers on the thread that posts it. The event dispatcher doesn't automatically create a thread or queue the work.

Normal gameplay input is handled during [`World`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/World.java) processing on the game thread. NPC and object interactions may wait for movement and reach requirements through the interaction system before their handlers run. Startup handlers also run on the game thread; startup events provide a separate task pool for blocking resource work.

If you add a callback on another thread, use [`GameService.sync()`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/GameService.java) to bring game-state work back to the game thread. A slow or blocking handler can delay the game. A failed handler can also stop the remaining dispatch for that event, so don't treat separate handlers as isolated jobs.

***
[Continue to Kotlin plugins.](Writing-Plugins)
