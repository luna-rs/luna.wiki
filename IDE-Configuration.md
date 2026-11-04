This section covers opening Luna in an IDE. It's optional: the commands on [Gradle Setup](Gradle-Setup) work without one.

## Importing the project

Open the repository root, or its `build.gradle.kts`, as a **Gradle** project. Use the project's Gradle wrapper and select **JDK 21** for both the project SDK and Gradle JVM. Let the initial Gradle import finish before trying to run anything.

The project uses Java and Kotlin. The Kotlin source roots configured by the build are:

* `src/main/java`
* `src/main/kotlin/api`
* `src/main/kotlin/engine`
* `src/main/kotlin/game`

The extra package directory beneath each Kotlin root is intentional. For example, the `game` source root contains a `game` package directory. Let Gradle import these settings instead of marking a different root by hand.

The old Maven import instructions don't apply to the current build.

## Building and running

Use the root project's `build` task to build and test, or its `run` task to launch the server. The main class is `io.luna.Luna`.

If you create an application run configuration yourself, set its working directory to the repository root. The server reads `data/luna.jsonc`, the cache, and the other data files relative to that directory. A run configuration pointing at a source or output folder will fail to find them.

## Kotlin imports

Examples in this wiki include their imports. You don't need a special IDE setting to make them work. Many existing scripts use `api.predef.*`, while extension functions are in `api.predef.ext.*` and individual API types may need their own imports.

See [Plugin Structure](Plugin-Structure) before adding a new script. The current system compiles scripts with the rest of the project, so an IDE error is often also a build error.

Source: [build.gradle.kts](https://github.com/luna-rs/luna/blob/master/build.gradle.kts).

***
[Return to Gradle setup.](Gradle-Setup)
