## The different jobs

There isn't one large function deciding every click a bot makes. Luna splits that work between several parts.

| Part | Its job |
| --- | --- |
| Reflexes | Notice an immediate condition and react to it. |
| Brain | Choose a new kind of work when the script stack is empty. |
| Coordinator | Turn that broad choice into a particular activity or script. |
| Script stack | Keep track of the current task and work waiting behind it. |
| Script | Carry out a behavior using game actions and suspendable helpers. |

A useful comparison is a person choosing to go fishing, concentrating on the trip, stopping to deal with something urgent, then returning to it. The brain chooses the goal; the script supplies the steps; the stack keeps unfinished work around; reflexes handle certain immediate reactions.

This is a comparison for understanding the design. Luna implements rules, weighted choices, state, and coroutines. It doesn't simulate a human brain or learn arbitrary behavior from experience.

## What happens each tick?

For an autonomous bot, the executable code in [`Bot.process()`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/Bot.java) does the following, after updating introductory activity preferences:

1. Process the speech stack. The bot can speak while doing other work.
2. Process reflexes. If a reflex takes over, skip the remaining steps for this bot's behavior pass.
3. Offer nearby contextual events to the registered injectors.
4. Process the current script stack entry. If any script work remains, don't consult the brain.
5. If the stack reports empty, ask the brain for a coordinator and run that coordinator.

These checks don't advance every script one instruction at a time. A started script has a coroutine whose continuations are scheduled separately on the game thread. [Coroutines and the Game Thread](Bots-Coroutines) explains where those continuations fit into a tick.

## Reflexes: automatic reactions

[`BotReflex`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/brain/BotReflex.java) checks registered [`ReflexBotScript`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/script/ReflexBotScript.kt) objects in insertion order. The first one whose `shouldReact()` returns true pauses the ordinary script stack and becomes the active reflex.

While that reflex's coroutine is active, the controller doesn't test the other reflexes or run the normal stack/brain pass. Once it is no longer running, the controller stops and clears it, then can continue with its built-in checks. Ordinary stack processing becomes possible again when no reflex takes the pass.

For example, [`EatFoodReflexScript`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/bot/scripts/EatFoodReflexScript.kt) checks whether the bot is nervous about its health and has food. If it should react, its `run()` asks the inventory handler to eat and finishes when the bot is no longer nervous or has no food left. It yields eating decisions to activities that explicitly manage their own food.

The default autonomous bot registers looting, death recovery, eating, and random-event reflex scripts. The controller also has built-in handling for teleother requests, appearance selection, dialogue continuation, and combat response. A dialogue continuation can send a message and take that behavior pass without creating a new script.

Combat response is different from a custom reflex script: it can insert a `CombatBotScript` at the **head** of the ordinary stack. That pauses the previous activity underneath it. Activities can suppress or own these responses through the existing flags and policies.

There isn't a universal numeric priority system here. Registered reflex order, the controller's check order, stack insertion, and activity-specific rules determine what happens first. An already active custom reflex also prevents another custom reflex from being selected by that pass.

## The brain: choosing a goal

[`BotBrain.process()`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/brain/BotBrain.java) runs when ordinary stack processing reports no work. It doesn't normally replace a running activity every tick.

It first considers explicit needs in order: cannon recovery, introductory scavenging, eligible introductory rune running, bank resource relief, bank maintenance, and deferred bank recovery. If none applies, it makes a weighted activity choice from the bot's preferences, with current eligibility checks and adjustments such as PK weighting and extra combat preference for young accounts.

An activity weight changes the odds of a choice. It isn't an instruction to interrupt a lower-weight script.

[`BotActivity`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/brain/BotActivity.java) connects activity categories to coordinators. For example, `TRAINING_SKILLS` uses `SkillingCoordinator(true)`. That coordinator chooses an eligible skill, asks its factory for a script, and puts the script at the tail of the stack.

Personality, preferences, and emotions provide inputs to these rules. For instance, preferred skills receive extra selection weight, while emotions help choose a combat response. These models influence concrete decisions where code consults them; they aren't a second scheduler independently running all of the bot's actions.

## Reacting to events around the bot

Bots can also react to events posted by the game. [`BotContextInjectorManager`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/injection/BotContextInjectorManager.java) keeps a per-tick buffer of `InjectableEvent` objects. When the bot reaches its injector pass, the manager checks the event's location and radius before offering it to injectors.

For each event, the first injector that reports it handled the event stops that event's injector traversal. The actual injector decides what to do: it might queue speech, request behavior, or decline. Events are cleared after the world's bot passes, so this isn't a permanent queue of everything a bot missed while a reflex was active.

This links the event/plugin system to bot behavior without requiring the brain to know every possible interaction. Interpreting this as separating immediate reactions, long-term choices, and reusable tasks is a useful reading of the design; the exact behavior still comes from each controller and script.

***
[Continue to next section.](Bots-Script-Stack)
