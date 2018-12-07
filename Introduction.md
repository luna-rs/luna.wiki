## How does it work?
The plugin design follows a pipeline based publish-subscribe model. In other words, it works by traversing events through listeners that are declared in scripts. When an event is posted, the engine will dispatch it to its pipeline containing listeners of its type. It will either then be linked to a listener by a matcher and terminated (optimization), or it will have to traverse all other listeners until the event is terminated or the traversal is complete. Event termination is the equivalent to declaring `break;` to end the traversal of the event in the pipeline.

Take for example, this script with a listener that doesn't terminate the event
```kotlin
import api.predef.*

on(ButtonClickEvent::class) { 
    plr.sendMessage("You clicked button with $id as its identifier.") 
}
```
and another similar one, but using a matcher that **does** terminate the event
```kotlin
import api.predef.*

button(1) { 
    plr.sendMessage("You clicked a button with 1 as its identifier.") 
}
```

Specfic functions that use a `Matcher` for optimizations like `button`, will terminate the event automatically. You will learn more about event interception functions in a later section.

## Learning Kotlin
Kotlin is a programming language within the Java ecosystem. It should be easy to pick up, especially if you're familiar with Java or Scala. Here are a few great resources to get you started

* [Basic syntax - Kotlin Programming Language](https://kotlinlang.org/docs/reference/basic-syntax.html)
* [The Ultimate Kotlin Tutorials for Beginners](https://www.callicoder.com/categories/kotlin/)

A lot of developers are turned off by the idea of having to learn a new language. Kotlin is such an expressive language that someone with very little programming knowledge can write simple scripts. For example...

```kotlin
// Sends player count!
import predef.api.*

cmd("players", RIGHTS_PLAYER) {
    val count = world.players.size
    plr.sendMessage("There are $count players online!")
}
```
One of the best ways to get started is to simply look at existing plugins. Give it a try!

## Why Kotlin?
A secondary language for plugins should be expressive, compact, and easy to understand. The language should also be compatible with and conceptually similar to Java (the primary language).

Kotlin fits that bill more than any other popular JVM language at the moment.
***
[Continue to next section.](https://github.com/luna-rs/luna/wiki/Plugin-Structure)


