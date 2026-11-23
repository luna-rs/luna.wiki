Add a command that any player can use. Create `src/main/kotlin/game/game/content/wikiGuide/` and put these two files in it.

## Add the information script

`info.plugin.kts`

```kotlin
package game.content.wikiGuide

import api.plugin.dsl.plugin

plugin {
    name = "Wiki guide"
    description = "Adds the wikiguide command."
    authors += "Your name"
}
```

## Add the command

`wikiGuide.kts`

```kotlin
package game.content.wikiGuide

import api.predef.cmd

cmd("wikiguide") {
    plr.sendMessage("Your first plugin is running!")
}
```

## Try it in game

Restart with `.\gradlew.bat run` on Windows or `./gradlew run` on Linux/macOS so Gradle compiles the new scripts. Log in to your local world and enter `::wikiguide`. You should see `Your first plugin is running!` in chat.

`cmd` registers a listener whose default rights allow ordinary players to use it. The listener receives a command event and `plr` is the player who entered it. Pick a unique command name to avoid registering multiple handlers for the same input.

[Run Luna locally](Getting-Started) · [Existing player commands](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/player/command/playerCmd.kts)
