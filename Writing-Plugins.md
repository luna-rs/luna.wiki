Gameplay plugins are Kotlin scripts compiled with the server. Start with a working [local world](Getting-Started), then try [the command example](Simple-Plugin-Example).

## Where to make a change

| Path | What belongs there |
| --- | --- |
| `src/main/kotlin/game/game/` | Gameplay such as skills, quests, NPC interactions, and commands. |
| `src/main/kotlin/engine/engine/` | Shared server behavior and engine scripts. |
| `src/main/kotlin/api/api/` | Kotlin APIs used by scripts. |
| `src/main/java/io/luna/` | Java engine, game objects, networking, and persistence. |
| `data/` | Server settings, definitions, and spawn data. |

For a change to existing gameplay, find its plugin and follow the nearest working example. Use `.kt` for shared classes and helpers, `.kts` to register handlers, and one `info.plugin.kts` per plugin package tree. Recompile and restart to pick up script changes. [Plugin structure](Plugin-Structure)

See [Events](Events) for handler order, [Plugin API](Plugin-API) for common helpers, and [Plugin troubleshooting](Plugin-Warnings-&-Errors) if your script fails to load. [Contribution guide](https://github.com/luna-rs/luna/blob/master/CONTRIBUTING.md)
