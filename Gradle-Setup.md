Follow [Run Luna locally](Getting-Started) for the complete server setup, from cloning to starting the world.

From the server repository root, use `.\gradlew.bat run` on Windows or `./gradlew run` on Linux/macOS. Use the wrapper’s `build` task to compile, package, and run checks. The `run` task starts the server with its dependencies and reads the game files from `data/`.

[Build configuration](https://github.com/luna-rs/luna/blob/master/build.gradle.kts)
