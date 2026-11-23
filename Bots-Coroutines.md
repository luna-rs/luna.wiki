Bot scripts run on the game thread through `GameCoroutineDispatcher`. When a script suspends for a delay or a condition, the world can keep processing movement, actions, and other players. The continuation returns to the game thread. [GameCoroutineDispatcher](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/GameCoroutineDispatcher.kt)

- Use the existing suspendable helpers for movement and interaction. A condition wait checks on world ticks and can time out.
- Read the helper’s result and recheck the actual game state. Reaching a target can succeed before the gameplay action has produced anything.
- Keep `Thread.sleep`, blocking I/O, and blocking future waits off the game thread. If a background task needs to touch the world, schedule that part through `GameService.sync(...)`.

A normal suspension continues with the same script execution. A [stack interruption](Bots-Script-Stack) cancels that execution and can later restart the script.

[Suspendable helpers](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/Suspendable.kt) · [GameService](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/GameService.java)
