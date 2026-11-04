## What is a bot?

A bot is a player controlled by the server. It isn't an NPC pretending to be a player, and it doesn't need a second copy of the client running somewhere.

The class is [`Bot`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/Bot.java), which extends [`Player`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/Player.java). That means the bot already has a player's position, walking queue, inventory, equipment, bank, skills, combat state, action queue, interfaces, and update flags. Bot code decides what to ask that player to do.

For example, chopping a tree still submits the normal `CutTreeAction`. The bot doesn't have a second Woodcutting system that adds logs and experience independently.

## Creating the player

[`Bot.Builder`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/Bot.java) constructs a bot. It needs a valid username and can be given a spawn position, personality, preferences, brain, or reflex controller. Omitted behavior components get defaults.

Building the object doesn't put it in the world. `Bot.login()` does that work:

1. It checks world capacity, duplicate online names, and whether an earlier save for the account is still pending.
2. It loads the account through the world's persistence service. Temporary bots discard loaded data and don't create save data.
3. It applies the loaded player data on the game executor. A new or temporary bot uses its configured spawn position; an existing bot can return to its saved position.
4. After clan-registration work finishes, it checks capacity and the online name again, adds the bot to the world's player list and bot repository, and marks it `ACTIVE`.

The normal `Player.onActive()` setup still runs, including posting `LoginEvent`. The bot also installs its reflex scripts. Login is asynchronous: it returns a `CompletableFuture`, rather than promising the player is active as soon as the method returns.

Normally you don't create the whole population yourself. [`BotScheduleService`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/schedule/BotScheduleService.java) manages scheduled returns, saved accounts, and newly generated bots. [`BotRepository`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/BotRepository.java) tracks saved names and online bots. Setting `bots.base_online_count` below `1` in `data/luna.jsonc` stops the automatic population scheduler; it doesn't remove the bot APIs.

## What the server processes

The bot occupies the same world player list as human players. During [`World.preSynchronize()`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/World.java), it receives the normal player processing for controllers, tolerance, incoming combat effects, actions, walking, and actions that need a movement retry. Luna then calls `Bot.process()` to handle its behavior.

This distinction matters. The player's action queue performs gameplay such as chopping or fighting. The bot's script stack controls the longer activity, such as finding trees, filling an inventory, and banking the logs. Those are two different kinds of work.

Bots can also produce the same gameplay events as humans. A simulated object click can reach an `object1` plugin handler, which starts a normal player action. Existing controllers, collision checks, skill requirements, and inventory limits still apply along that path.

## What replaces the client?

An autonomous bot has a [`BotClient`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/io/BotClient.java). This extends `GameClient`, but uses a dummy `BotChannel` instead of a real network socket. There is no login packet exchange or remote display for this client.

There are two directions to keep straight:

| Direction | Bot component | What happens |
| --- | --- | --- |
| Bot to server | `BotOutputMessageHandler` | Builds synthetic client messages, such as an object click, and queues them for the normal message readers. |
| Server to bot | `BotInputMessageHandler` | Records server message objects delivered by `BotClient.flush()`, so behavior can inspect or wait for a response. |

The names are from the bot's point of view: **output** is what the bot sends; **input** is what it receives. [`GameClient.handleDecodedMessages()`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/client/GameClient.java) processes the queued synthetic messages during the world's input phase, just as it processes decoded human input.

Higher-level [`BotActionHandler`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/action/BotActionHandler.kt) helpers combine interactions, travel, inventory operations, banking, and waiting. They can also call server APIs directly. Don't assume every bot operation literally becomes a packet, or that every helper verifies the final gameplay result.

## Where bots are treated differently

Other players still receive the bot's movement, appearance, chat, and combat updates. Luna builds its player update data, so the bot is visible in their clients.

The bot itself doesn't need a rendered local scene. `World.synchronize()` skips the normal player/NPC viewport packets for autonomous bots. `Bot.getLocalMobs()` is unsupported; bot behavior uses other world lookups and `getLocalHumans()` for its tracked human-session view. It also receives server message objects in memory rather than encoded network output.

The lifecycle differs too. Autonomous bots enter through `Bot.login()`, and the population scheduler manages future logouts and returns through the repository's scheduling hooks. Non-temporary bots can save player and bot-specific state through the configured serializer. Saving a behavior means saving its supported data, not freezing a running coroutine.

Some behavior includes deliberate bot assistance. For example, the shared skilling script can provision a basic emergency tool in the bank when ordinary tool acquisition fails. Sharing player systems doesn't mean the server treats every bot decision or preparation step exactly like a human clicking a client.

## Connected developer characters

There is one detail worth knowing before checking a player's Java class. [`PlayerAutomation`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/PlayerAutomation.java) can create a `Bot` instance for an authenticated developer account. In this mode, `isConnectedPlayer()` is true and `isBot()` is false.

That character keeps its real client, normal login, player viewport, inventory, and world entity. The bot facilities stay dormant until a developer explicitly injects a script. Automation uses the script/reflex facilities without consulting the autonomous brain or population scheduler. Deliberate client input, such as walking or clicking an item, stops it before that input is handled. `::autostop` also stops it.

So a `Bot` instance alone doesn't prove that an account is an autonomous population bot. Code such as [`BotTypes`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/bot/BotTypes.kt) makes that distinction explicitly.

***
[Continue to next section.](Bots-Control)
