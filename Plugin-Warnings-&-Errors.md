| Symptom | Where to look |
| --- | --- |
| Kotlin compile error | Start with the first compiler error. Check the import and compare it with a working script that uses the same API. |
| Startup fails while loading a plugin | Check the package declaration and its location under a configured source root. Check for missing metadata or an `info.plugin.kts` nested inside another plugin. |
| A second `HIGH` listener is rejected | Find the existing `HIGH` handler for that event and use the priority appropriate for your change. |
| A command or click runs twice | Search for other handlers registered for the same command or ID. Matching handlers can share a key. |
| The old behavior still runs | Restart via the wrapper from the checkout you edited. Gradle recompiles the scripts before launching. |
| The game stalls during a handler | Check the first exception or a thread dump. Keep blocking file, network, and future waits off the game thread. |

[Plugin structure](Plugin-Structure) · [Events](Events)
