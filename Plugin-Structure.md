## What is a plugin?

A plugin is a group of files contained within a package tree that make up a specific piece of content. It contains an information script, content scripts, and any supporting Kotlin classes.

The current project uses these source roots:

| Folder | What belongs here |
| --- | --- |
| `src/main/java` | Java engine code. |
| `src/main/kotlin/api` | Kotlin APIs and helpers used by content. |
| `src/main/kotlin/engine` | Engine-side Kotlin scripts and supporting code. |
| `src/main/kotlin/game` | Gameplay plugins and their supporting code. |

The extra package directory is intentional. For example, package `game.content.wikiGuide` belongs in `src/main/kotlin/game/game/content/wikiGuide/`, because `src/main/kotlin/game` is the source root. These roots are configured in [`build.gradle.kts`](https://github.com/luna-rs/luna/blob/master/build.gradle.kts).

## Supporting code (.kt)

A `.kt` file contains ordinary compiled Kotlin classes, objects, properties, or functions. Use one when several scripts need to share code, or when a behavior deserves its own class.

Supporting code can call other Kotlin and Java code in the project. Keep the engine and content responsibilities clear rather than making engine code depend on the details of one gameplay plugin.

## Content scripts (.kts)

A `.kts` file contains the declarations that set up the plugin, such as event handlers and shops. Luna compiles these scripts during the Gradle build. They aren't read and interpreted from a loose `plugins` folder when the server starts.

Put a package declaration at the top, then import the APIs you use. `import api.predef.*` provides common functions such as `on` and `cmd`, but it doesn't automatically import every event, extension, or builder in the project.

Code at the top level runs when Luna constructs the compiled script during startup. A listener's body runs later when its event occurs. Put world initialization that needs the started world inside a `ServerLaunchEvent` handler. Use `ServerReadyEvent` when it must run after all launch handlers and their startup tasks have finished.

Current imports for those events are:

```kotlin
import io.luna.game.event.impl.ServerStateChangedEvent.ServerLaunchEvent
import io.luna.game.event.impl.ServerStateChangedEvent.ServerReadyEvent
```

## Information script (info.plugin.kts)

Every plugin needs `info.plugin.kts` in its top-level package. It calls `plugin { ... }` to supply a name and description. Version and authors can also be supplied. See the [small complete example](Simple-Plugin-Example).

Regular scripts in that package and its subpackages belong to the plugin. Don't place another `info.plugin.kts` inside an existing plugin's package tree: nested plugins are rejected. There is no `plugin.toml` requirement in the current loader.

## How Luna loads it

[`PluginBootstrap`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/plugin/PluginBootstrap.java) scans the compiled classpath for Kotlin script classes. It finds the information scripts, validates package ownership, constructs each information script to collect its metadata, then constructs that plugin's content scripts.

Calls to `on`, `cmd`, and the other registration functions collect listeners during that construction. The bootstrap attaches each listener to its owning script and installs the event pipelines. [`PluginManager`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/plugin/PluginManager.java) then uses those pipelines when events are posted.

[`GameService`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/GameService.java) runs plugin loading as part of game-thread startup, before the world launches and before players can log in. The current startup path loads the discovered plugins; the old plugin GUI instructions don't describe this path.

After changing a script or a `.kt` class, stop the server, build with the wrapper, then start it again. [Gradle Setup](Gradle-Setup) covers those commands.

***
[Continue to the plugin API.](Plugin-API)
