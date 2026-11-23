Each bot has a queue of scripts with the active or next script at the head.

| Method | Effect |
| --- | --- |
| `push` or `pushTail` | Queue work at the end. |
| `pushHead` | Pause the current script and put urgent work ahead of it. |
| `softPushHead` | Add a follow-up directly behind the current script. |

`BotScript` runs `init(resumed)` before looping through `run()`. Returning `true` from either ends the activity. The script yields between main cycles and runs `finish()` on exit. An uncancelled completion can schedule follow-up work through `completed()`.

Pausing cancels the current coroutine and leaves the script in the queue. When it gets another turn, it starts a fresh coroutine with `init(true)`. Recheck the bot’s location, target, and inventory when resuming. A script can survive logout if it supplies a snapshot and has a registered restore constructor. The snapshot stores the activity’s data. [BotScriptStack](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/script/BotScriptStack.java) · [BotScript](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/script/BotScript.kt) · [Script registration](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/bot/scripts/registerScripts.kts)

[Coroutines and the game thread](Bots-Coroutines)
