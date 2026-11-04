Let's use what we've just learned to write a simple plugin. The plugin we're going to write adds a command that sends a message to the player.

All of this can be done nicely with one small content script and its information script. Create this directory:

```text
src/main/kotlin/game/game/content/wikiGuide/
```

That directory is package `game.content.wikiGuide`. The repeated `game` in the path comes from the project's configured source root.

## Add the information script

Create `info.plugin.kts` in that directory containing:

```kotlin
package game.content.wikiGuide

import api.plugin.dsl.plugin

plugin {
    name = "Wiki guide"
    description = "A small command for learning how plugins work."
    version = "1.0"
    authors += "Your name"
}
```

Replace `Your name` with your own name. `plugin` stores the metadata the loader uses to identify this plugin. The name and description are required; version and authors describe it. There is no separate TOML file.

## Add the command

Create `wikiGuide.kts` in the same directory containing:

```kotlin
package game.content.wikiGuide

import api.predef.*

cmd("wikiguide") {
    plr.sendMessage("Your first plugin is running!")
}
```

`cmd` registers a handler for the command named `wikiguide`. Its default rights are `RIGHTS_PLAYER`, so ordinary players can use it. The body receives a `CommandEvent`, and `plr` is the player who entered the command.

The declaration runs while the plugin loads. The message is sent later, when that player uses the command.

## Build and run

Stop the server if it's running. Open a terminal in the repository root, where the Gradle wrapper lives.

On Windows PowerShell:

```powershell
.\gradlew.bat build
.\gradlew.bat run
```

On Linux or macOS:

```sh
./gradlew build
./gradlew run
```

`build` compiles the scripts and runs the project's checks. `run` starts the server; it also compiles changes it needs before launching. The [Gradle setup guide](Gradle-Setup) covers the JDK, cache, and first-run configuration.

Watch for the startup message reporting how many Kotlin plugins and scripts loaded. A missing information script or invalid package structure fails plugin loading, so read the first error if startup stops there.

Once startup finishes, log in with your local client and enter:

```text
::wikiguide
```

You should see `Your first plugin is running!` in chat.

## What just happened?

[`PluginBootstrap`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/plugin/PluginBootstrap.java) discovered the compiled information and content scripts, collected the metadata, and registered the command handler.

The client then sent a command packet. [`CommandMessageReader`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/msg/in/CommandMessageReader.java) decoded it into a `CommandEvent`. After validation and controller checks, the event reached the command matcher. The matcher found `wikiguide`, checked the required rights, and ran the body for that player.

Which completes a small plugin! You can now replace the message with your own behavior, or look at [`playerCmd.kts`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/player/command/playerCmd.kts) for existing commands. Keep the command name distinct unless you intend several handlers to run for the same command.

***
[Continue to bots.](Bots)
