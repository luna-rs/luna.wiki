A plugin is a package tree with an `info.plugin.kts` at its root. Content scripts in the package and its subpackages belong to that plugin. Add a new metadata script only for a new plugin outside existing plugin package trees.

| File | Purpose |
| --- | --- |
| `info.plugin.kts` | Calls `plugin { ... }` with a name and description. Version and authors are optional. |
| Other `.kts` files | Register handlers and declare content at startup. |
| `.kt` files | Hold supporting types and functions. |

The repeated directory in `src/main/kotlin/game/game/` is intentional. The first `game` is the Gradle source root and the second starts the Kotlin package path.

Gradle compiles scripts into classes. At startup, `PluginBootstrap` finds the metadata, associates the scripts with their owning plugins, and registers their listeners. Handler bodies run when their events are posted. Use `ServerLaunchEvent` for world startup work and `ServerReadyEvent` for work that needs the launch tasks to finish first.

[Command example](Simple-Plugin-Example) · [PluginBootstrap](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/plugin/PluginBootstrap.java)
