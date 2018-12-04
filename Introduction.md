## How does it work?
The plugin design follows a pipeline based publish-subscribe model. In other words, it works by sending events to listeners that are declared in scripts. Take for example, this script
```kotlin
import api.*

button(1) { it.plr.sendMessage("You clicked button with 1 as its identifier.") }
```
and this engine code

```java
...
int buttonId = buffer.getValue();
plugins.post(new ButtonClickEvent(plr, buttonId));
```
Posting the event sends it to all listeners listening for `ButtonClickEvent`. It will iterate through every listener until there are no more left or until its terminated. Specfic functions, like `button` will terminate the event automatically.

Then in game, if we click a button with an identifier of `1` we will get the message `You clicked button with 1 as its identifier.`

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
One of the best ways to get started, is to simply look at existing plugins. Give it a try!

## Why Kotlin?
A secondary language for plugins should be expressive, compact, and easy to understand. The language should also be compatible with and conceptually similar to Java (the primary language).

Kotlin fits that bill more than any other popular JVM language at the moment.
***
[Continue to next section.](https://github.com/luna-rs/luna/wiki/Plugin-Structure)


