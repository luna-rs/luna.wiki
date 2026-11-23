An autonomous bot has three main layers of behavior.

| Layer | What it does |
| --- | --- |
| Reflexes | Handle urgent conditions such as eating or reacting to combat. |
| Brain and coordinators | When the script stack is empty, the brain selects a goal based on the bot’s needs and preferences. A coordinator chooses and queues work for that goal. |
| Script stack | Runs the current activity, such as training a skill, banking, or trading. |

In a normal autonomous tick, `Bot.process()` handles speech and reflexes, then checks ambient conversations and context events when the reflex permits it. The bot processes its stack before asking the brain for new work. [Bot.process()](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/Bot.java) · [BotBrain](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/model/mob/bot/brain/BotBrain.java)

Trade and supply helpers use the bot’s inventory, budget, and available trading partners. When changing a trade script, check both trade screens and account for changed offers or inventory between waits. [Bot trading code](https://github.com/luna-rs/luna/tree/master/src/main/kotlin/api/api/bot/action/trading)

[Script stack](Bots-Script-Stack)
