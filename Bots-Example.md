Let's use what we've just learned to follow a Woodcutting session. This is existing behavior, rather than a new example script that bypasses the normal systems.

We'll follow one possible path: an active autonomous bot has no queued work, the brain's urgent needs don't apply, skill training is selected, and Woodcutting wins the skill choice. The bot can use an ordinary tree and a suitable axe. Weighted choices, available supplies, and travel can produce a different session for another bot.

## 1. Choose something to do

During `Bot.process()`, speech is processed and reflexes get their chance. Suppose none takes over. Context injectors get their pass, then the script stack reports empty.

[`BotBrain`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/brain/BotBrain.java) checks its explicit needs and makes the weighted activity choice. `TRAINING_SKILLS` selects a [`SkillingCoordinator(true)`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/engine/engine/bot/coordinator/skill/SkillingCoordinator.kt).

That coordinator weights eligible supported skills. In training mode, lower-level skills receive more level-based weight, and preferred skills get a bonus. In this example it chooses Woodcutting and asks [`WoodcuttingScriptFactory`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/engine/engine/bot/coordinator/skill/WoodcuttingScriptFactory.kt) for a training script.

The factory chooses a supported tree activity and its candidate subzones, then constructs `CutTreeBotScript` with the chosen trees, duration, and zones. The coordinator calls `bot.scriptStack.push(...)`, adding it at the tail. The brain has selected a goal; it won't select a competing one while this stack still has work.

## 2. Start the script and prepare

On a later stack pass, `BotScriptStack.process()` starts the idle head. [`BotScript.start()`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/script/BotScript.kt) launches its coroutine on the game scope and calls `init(false)` after the activity's safety checks pass.

The shared [`ZonedBotScript`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/script/ZonedBotScript.kt) lifecycle calls the skilling initialization hook. [`SkillingBotScript`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/skill/SkillingBotScript.kt) checks the required level and requirements, resolves a usable tool, and decides whether initial banking is needed. If the bot already carries its axe and has space, that initial bank trip can be skipped. Otherwise the normal banking helpers travel, deposit, and withdraw as needed.

The script then yields before entering its main `run()` cycle. Nothing is blocking a thread waiting for the first tree. The dispatcher has queued the continuation for a later game-thread yield batch.

## 3. Find a tree and reach it

The zoned lifecycle selects an available work zone and uses travel helpers as needed. Once close enough to work, [`TargetingZonedBotScript`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/script/TargetingZonedBotScript.kt) searches for a focus.

[`CutTreeBotScript.find()`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/bot/scripts/skills/CutTreeBotScript.kt) finds matching tree objects in the zone's search area. The targeting layer orders the candidates, checks their current state, and attempts the normal first-option interaction.

[`BotInteractionActionHandler.interact()`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/action/BotInteractionActionHandler.kt) approaches an allowed stand through the web-walker. Travel may suspend while a navigation result is pending. During that time the world still processes the bot's walking, along with every other player's actions.

After arrival, the helper sends `bot.output.sendObjectInteraction(1, target)`, then awaits its interaction condition. The wait is checked by a scheduled world task. When it passes or times out, the channel signals the coroutine. A successful reach check is only evidence of reaching the tree; it doesn't mean chopping has already produced a log.

## 4. The normal game receives the click

The synthetic object-click message is queued in `BotClient`. At the world's input phase, the inherited `GameClient.handleDecodedMessages()` hands it to [`ObjectClickMessageReader`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/msg/in/ObjectClickMessageReader.java).

That reader resolves the live object and produces an `ObjectFirstClickEvent`. The normal event and interaction flow reaches the Woodcutting plugin's `object1` handler. Here is the existing registration in [`cutTree.kts`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/skill/woodcutting/cutTree/cutTree.kts):

```kotlin
TreeStump.TREE_ID_MAP.entries.forEach { (id, stump) ->
    object1(id) { cutTree(plr, stump.tree, gameObject) }
}
```

For each tree object ID, the handler calls `cutTree` with the event's player and object. The function finds the player's axe and submits a `CutTreeAction`. Its parameter is `Player`, so this is the same gameplay code used for human players.

This is where the earlier plugin documentation connects to bots: the bot supplies an input, the server produces an event, and an existing gameplay listener starts the native action.

## 5. Chop while the script waits and checks

[`CutTreeAction`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/skill/woodcutting/cutTree/CutTreeAction.kt) belongs to the player's native action queue. It checks inventory space, Woodcutting level, the tree's state, and whether the axe is still available. It performs swings and timed attempts, adds real logs on success, awards experience, and can replace a felled tree with a stump and schedule its return.

The bot script doesn't run that action in a tight coroutine loop. Its targeting layer retains a valid focus, retries interaction if no weak action remains, and searches again when the focus is invalid. The zoned loop uses `naturalMicroDelay()` between passes, while `BotScript` yields before the next `run()` cycle. Timed suspension and tick scheduling make the next pass possible.

If the inventory fills, the zoned/skilling lifecycle requests banking. If no interactable target can be found within the tree script's search deadline, that work zone can be rejected rather than searched forever. These are decisions in the existing script hierarchy, not new goals chosen by the brain each swing.

## 6. An interruption

Suppose health drops and the eating reflex is eligible. `BotReflex` pauses the ordinary tree script and starts `EatFoodReflexScript`. The tree script's coroutine is cancelled; the zoned and targeting pause hooks discard cached travel/target context. The eating reflex runs on its own game-scope coroutine while the ordinary stack pass is withheld.

When eating finishes and no other reflex takes over, stack processing can start the same tree script again. It calls `init(true)` in a new coroutine and rebuilds the state it needs. It doesn't return to an old suspended object click. Native game actions have their own state and interruption rules, which the resumed script checks again.

If the bot is attacked and the built-in combat response applies, `BotReflex` instead pushes a `CombatBotScript` at the head. The tree script remains paused behind that ordinary child. When the child finishes and is removed, the earlier activity becomes eligible to start again.

## 7. Finish the session

On the uncomplicated path, the configured session duration eventually expires. The zoned `run()` returns completion, the coroutine runs `finish()`, and an uncancelled exit reaches [`CutTreeBotScript.completed()`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/bot/scripts/skills/CutTreeBotScript.kt).

That callback can queue Firemaking or Fletching, subject to its existing chance, preference, and profit-mode checks. Otherwise nothing is added. The stack removes the finished tree script on a processing pass; it starts queued follow-up work on a later pass, or eventually reports empty so the brain can choose another goal.

The player, controller, and gameplay action have different lifetimes throughout this example. The `Bot` is the player in the world. The brain selected Woodcutting. The script stack owned the session and its interruption. The coroutine made the steps readable while allowing waits. The normal event handler and action queue did the chopping.

***
[Go back to bots.](Bots) · [Go back to home.](Home)
