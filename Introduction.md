## How does it work?

The plugin model design is based on the publish-subscribe pattern. In other words, it works by sending objects filled with data (an `Event`) to listeners declared in scripts.

The [Events](Events) page explains that part. Plugins group those listeners and their supporting code into a piece of content, such as fishing, a minigame, or a set of commands.

## Learning Kotlin

Kotlin is a programming language within the Java ecosystem. It should be easy to pick up, especially if you're familiar with Java. Kotlin and Java code can call each other, so a plugin can use the same player, item, and world classes as the engine.

Start with Kotlin's [basic syntax](https://kotlinlang.org/docs/basic-syntax.html). One of the best ways to get started is to simply look at existing plugins. Give it a try!

For instance, the current [`playerCmd.kts`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/player/command/playerCmd.kts) uses `cmd("players")` to register a command. Its body sends the player separate counts for real players and bots.

## Why Kotlin?

A secondary language for plugins should be expressive, compact, and easy to understand. The language should also be compatible with and conceptually similar to Java, the primary engine language.

Kotlin fits those requirements. Small listeners can stay small, while more involved systems can use ordinary classes and functions.

***
[Continue to plugin structure.](Plugin-Structure)
