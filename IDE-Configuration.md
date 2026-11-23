Open the server repository as a Gradle project. Select **JDK 21** for the project SDK and the Gradle JVM, then let the IDE import the source roots from the build.

Use Gradle’s `run` task, or run `io.luna.Luna` with the repository root as the working directory so it can find `data/`. Follow [Run Luna locally](Getting-Started) to set up the cache and configure the server.

[Build configuration](https://github.com/luna-rs/luna/blob/master/build.gradle.kts)
