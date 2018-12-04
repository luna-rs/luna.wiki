## Learning Kotlin
Kotlin is a programming language within the Java ecosystem. It should be easy to pick up, especially if you're familiar with Java or Scala. Here are a few great resources to get you started

* [Basic syntax - Kotlin Programming Language](https://kotlinlang.org/docs/reference/basic-syntax.html)
* [The Ultimate Kotlin Tutorials for Beginners](https://www.callicoder.com/categories/kotlin/)

A lot of developers are turned off by the idea of having to learn a new language. Kotlin is such an expressive language that someone with very little programming knowledge can write simple scripts. For example...

```kotlin
// Sends player count!
import api.*

cmd("players", RIGHTS_PLAYER) {
    val count = world.players.size
    it.plr.sendMessage("There are $count players online!")
}
```
One of the best ways to get started is to simply look at existing plugins. Give it a try!

## Why Kotlin?
A secondary language for plugins should be expressive, compact, and easy to understand. The language should also be compatible with and conceptually similar to Java (the primary language).

Kotlin fits that bill more than any other popular JVM language at the moment.
***
[Continue to next section.](https://github.com/luna-rs/luna/wiki/Plugin-Structure)


