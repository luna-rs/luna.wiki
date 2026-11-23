The engine posts events for actions such as logging in, entering a command, and interacting with an object. Kotlin scripts register listeners that handle those events.

Use `on(EventType::class) { ... }` for a general listener. Use `cmd`, `button`, `npc1`, or `object1` when you know the command name or interaction ID. The handler’s receiver provides the event fields, including `plr` for a player event. [Event helpers](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/predef/EventPredef.kt)

## Handler order

Luna runs the single `HIGH` listener first, then `NORMAL` listeners, keyed matches, and `LOW` listeners. Plain `on` defaults to `LOW`. The `on(...).filter { ... }.then { ... }` form registers at `NORMAL`. Multiple listeners can run for the same event or matcher key. Returning from one listener leaves the remaining dispatch in place. [EventListenerPipeline](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/event/EventListenerPipeline.java)

## Game thread

Listeners execute on the thread that posts the event. Normal gameplay input is processed on the game thread, and object or NPC interactions can wait until the player reaches the target. Keep handlers short and use `GameService.sync(...)` to schedule game-state access from another thread. [GameService](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/GameService.java)
