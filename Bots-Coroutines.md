## What is a coroutine?

A coroutine is a piece of code that can pause at a suspension point and continue later. It remembers the local state needed to continue, without keeping a thread occupied while it waits.

That lets a script read like a sequence: travel to a tree, wait until it is reached, send the click, wait for the interaction, then decide what to do next. Between those steps, the server can process other players, movement, combat, and scheduled tasks.

A coroutine does **not** automatically mean a separate thread. In Luna, ordinary bot-script code runs through [`GameCoroutineDispatcher`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/GameCoroutineDispatcher.kt) on the game thread.

## Suspending and blocking are different

Suppose a bot needs a short pause. Existing scripts use suspendable helpers such as:

```kotlin
import api.bot.Suspendable.naturalMicroDelay

// Inside a suspend function in a bot script:
bot.naturalMicroDelay()
```

This suspends for a randomized delay of 600–1200 milliseconds. The coroutine isn't running while that delay is pending. The game thread is free to carry on.

`Thread.sleep(...)` is different: it occupies the calling thread for the wait. Using it in a bot script would hold up the game thread. The same problem applies to blocking file/network operations, waiting on a future with `join()` or `get()`, and expensive calculations. Declaring a function `suspend` doesn't make its contents nonblocking or move them to a worker thread.

Use the established suspendable actions. When separate background work is appropriate, keep game-state access on the game thread and hand its result back through the existing game executor. Never block the game thread waiting for work that itself needs that thread to finish.

## Who runs the next piece?

[`GameCoroutineScope`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/GameCoroutineScope.kt) combines a `SupervisorJob` with `GameCoroutineDispatcher`. `BotScript.start()` and `ReflexBotScript.start()` launch their jobs in this scope.

The dispatcher has two paths:

| Continuation | Where Luna puts it |
| --- | --- |
| Ordinary dispatch | `GameService.gameExecutor` |
| `yield()` | `GameService.yield(...)`, which queues a yielded continuation |

A **continuation** is simply the code and saved state needed to continue after suspension. The game executor runs a submitted continuation immediately if the caller is already on the game thread. From another thread, it queues it for the game-thread synchronization pass.

For a timed Kotlin `delay`, the timing machinery can signal readiness outside the game thread, but this dispatcher's continuation still returns to the game executor. The bot script doesn't become a free-running timer thread.

## How this fits into ticks

[`GameService`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/GameService.java) schedules the world at a fixed 600-millisecond interval. A normal game iteration does this:

1. Run the batch of yielded continuations that was already queued at the start of the batch.
2. Drain synchronization callbacks, including continuations submitted from other threads.
3. Call `World.process()` to run scheduled world tasks and the world phases.

The yield batch size is captured before it runs. If a coroutine yields again during that batch, its new continuation stays queued for a later batch. This prevents a script's yielding loop from consuming the whole tick.

`BotScript` yields before each main `run()` cycle. Reflex-script loops yield as well. However, don't translate this into “every suspension lasts exactly one tick.” Initialization can run inline, a condition can resume during scheduled world tasks, and wall-clock delays become runnable according to their timers and the next available game-thread pass. A late or overloaded tick can delay all of them.

The player's native actions and walking also advance during world processing. A suspended script doesn't stop those systems. It is often waiting **for** those systems to change the state it is watching.

## Waiting for a condition or response

[`SuspendableCondition`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/SuspendableCondition.kt) schedules a world task to check a condition every tick. When the condition passes, it sends `true` through a channel. If its timeout is reached, it sends `false`. [`SuspendableFuture.await()`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/SuspendableFuture.kt) suspends while waiting to receive that signal.

For example, [`BotInteractionActionHandler`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/action/BotInteractionActionHandler.kt) can navigate to an allowed interaction position, send a native click, then await a condition with a ten-second timeout. For ordinary object interactions, that condition checks that walking is empty and the target is reached. It doesn't prove that a log was cut or an interface opened. Callers must check the actual outcome when that matters.

The helpers in [`Suspendable`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/Suspendable.kt) also support waiting for selected server message objects. Those waits inspect the bot's received-message buffer on scheduled checks. They aren't a separate network connection listening in another client process.

## Completion, interruption, and cancellation

When a wait completes, its result becomes available and the coroutine can continue on the dispatcher. A timeout returns the helper's failure result so the script can retry, choose another target, or finish. A function returning `false` doesn't have one universal meaning; read that function's contract.

Cancellation requests stop the coroutine at cancellable suspension points or explicit activity checks. `SuspendableFuture.await()` closes its channel when it exits, and the condition's scheduled task stops when it sees the closed channel. Navigation helpers also contain cancellation cleanup for the movement they own.

Pausing a bot script cancels that job and later starts a new job with `init(resumed = true)`, as explained in [The Script Stack](Bots-Script-Stack). This differs from an ordinary wait, which resumes the same coroutine after the suspension point.

Finally, server shutdown cancels the shared coroutine scope and drains accepted game-thread work before saving players. A script shouldn't rely on arbitrary background work continuing after shutdown.

***
[Continue to next section.](Bots-Example)
