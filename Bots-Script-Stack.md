## What is a stack?

Think of a stack of papers on a desk. The paper on top is what you're working on. If something urgent arrives, you can put it on top, deal with it, then return to the paper underneath.

Luna's [`BotScriptStack`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/script/BotScriptStack.java) uses that idea for interruptions, but it also supports an ordinary queue. Internally it uses a `Deque`, a collection that can add or remove entries at either end. The **head** is the current or next script. Entries behind it wait their turn.

The script stack belongs to one bot. It isn't the Java call stack, and it isn't the player's native action queue. One bot script can organize a whole skilling session while the player's action queue performs individual interactions during it.

## Adding work

There are three main insertion choices:

| Method | Result |
| --- | --- |
| `push(script)` or `pushTail(script)` | Add ordinary work at the end. The current script continues. |
| `pushHead(script)` | Pause the current script and put the new script in front of it. |
| `softPushHead(script)` | Put a follow-up directly behind the current script, ahead of older queued work. Don't pause the current script. |

For example, suppose the buffer contains:

```text
head → CutTreeBotScript → queued errand → tail
```

The built-in combat reflex can call `pushHead(new CombatBotScript(...))`. The result is:

```text
head → CombatBotScript → paused CutTreeBotScript → queued errand → tail
```

The earlier tree script remains in the buffer. It hasn't been discarded or turned into a second simultaneously active ordinary script.

An inserted script normally waits for `BotScriptStack.process()` to start it. One special case is `softPushHead` on an empty buffer: it starts the script immediately and inserts it as the first entry.

## Starting and finishing a script

On its processing pass, the stack looks at the head. If that script is idle or paused, it calls `start()`. If the script has finished, it removes it. It doesn't loop through the entire buffer starting every waiting script in the same pass.

[`BotScript`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/script/BotScript.kt) supplies the ordinary script lifecycle:

1. `start()` creates a coroutine job in `GameCoroutineScope`.
2. The script checks that the bot is active and that its action-safety policy permits work.
3. `init(resumed)` prepares the activity. Returning `true` ends it before the main loop.
4. The coroutine yields, rechecks safety, and calls `run()` repeatedly. `false` means continue; `true` means finish.
5. The coroutine enters `finish()` from its `finally` block. An uncancelled exit can then call `completed()` to arrange follow-up work.

The ordinary safety policy waits through death, locks, strong actions, and combat. Combat scripts explicitly use a different policy so fighting and escaping can proceed. These checks don't make a whole multi-step behavior atomic: after a suspension, the world may have changed.

Once the head's coroutine has completed, the next stack pass removes it. A later pass can start the next entry. The brain waits until the stack reports empty on a pass; removing the last entry doesn't also choose a new goal in that same call.

## What does pausing actually do?

Pausing **cancels the current coroutine job**. It calls the script's `paused()` hook first, and leaves the script object in the buffer. Cancellation exits through `finish()`; it doesn't call the ordinary completion callback.

When that same object returns to the head, `start()` launches a **new** coroutine and calls `init(resumed = true)`. It does not jump back to the exact suspended instruction in the old coroutine.

This is where the paper-stack comparison stops being exact. A script needs fields and initialization code that know how to recover. The shared zoned scripts clear their cached bank, active zone, and targeting information when paused, then rebuild the context needed to continue. A partially completed interaction must be checked again.

Reflex scripts also use this mechanism. A custom reflex pauses the ordinary head and runs outside the ordinary buffer. Once no reflex takes over, ordinary stack processing can start that paused head again. A built-in combat response instead inserts an ordinary combat script ahead of it.

## Failure and cancellation

An exception caught from initialization or the main loop is logged and stops that execution. Explicit `stop()` requests permanent termination of running or paused work; a later `start()` won't restart that terminated instance. `stopCurrent()` removes and cancels the current entry. `stopAll()` clears the buffer and stops its work without shutting down the stack itself.

Cancellation is cooperative. Code reaches a cancellable suspension or checks its coroutine state, then exits. `finish()` is attempted on that exit, but it still runs in the coroutine's cancellation context; a cleanup operation that suspends can itself be cancelled. Keep cleanup small, and don't assume cancellation rolls back an interaction that the game already accepted.

Other queued entries aren't automatically failed because one script failed. Once the failed head is complete and removed, the stack can consider the next entry. `GameCoroutineScope` uses a `SupervisorJob`, so one child failure doesn't automatically cancel every other bot's job.

## Starting another task

A script can use the same insertion methods as a coordinator. Urgent work can go in front; a continuation can go directly behind; ordinary follow-up work can go at the tail.

For a real example, [`CutTreeBotScript.completed()`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/bot/scripts/skills/CutTreeBotScript.kt) may queue Firemaking or Fletching after a normal Woodcutting session. Several production scripts use `softPushHead` to arrange preparation and continuation. Inserting work doesn't automatically await its result like a function call. Scripts have to arrange their own continuation and saved state.

## What survives a logout?

`BotScriptStack.save()` writes ordered snapshots for resumable entries. A script supplies its serializable state through `snapshot()`, and [`BotScriptManager`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/script/BotScriptManager.java) reconstructs registered types when the buffer is loaded.

[`registerScripts.kts`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/bot/scripts/registerScripts.kts) registers constructors during `ServerLaunchEvent`. A script with no snapshot data isn't restored as live work. Finished and terminated work is omitted from saves.

The saved data might say which trees a bot was chopping and how much session time remains. It doesn't contain a coroutine, a running navigation request, or a frozen reference to a tree in the world. Restored scripts initialize against the world that exists when they return.

***
[Continue to next section.](Bots-Coroutines)
