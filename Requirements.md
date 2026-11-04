Here are the things you'll need to follow this setup guide.

## Java and build tools

* **A JDK 21 installation.** Use the full JDK, which includes the compiler. Luna compiles Java and Kotlin for Java 21, and the build doesn't configure a toolchain to download a JDK for you.
* **Git**, to clone the repository.
* **Internet access for the first build**, so the wrapper can download Gradle and the project's dependencies.

You don't need to install Gradle, Kotlin, Maven, or the project's library JARs separately. The repository includes `gradlew`, `gradlew.bat`, and the Gradle wrapper files. The wrapper selects **Gradle 8.14.1**, and the build selects **Kotlin 1.9.25**.

An IDE is optional. If you use one, import the project as Gradle and select JDK 21. See [IDE Configuration](IDE-Configuration).

## Game files

The server needs a compatible **#377 cache**. It isn't included in Git. The Luna client's [release downloads](https://github.com/luna-rs/luna-client/releases) include a `cache.zip` asset; see [Downloads](Downloads) for the current links.

The server's cache directory must contain these six files directly:

```text
data/game/cache/main_file_cache.dat
data/game/cache/main_file_cache.idx0
data/game/cache/main_file_cache.idx1
data/game/cache/main_file_cache.idx2
data/game/cache/main_file_cache.idx3
data/game/cache/main_file_cache.idx4
```

Extract the archive and copy these files into that directory. Don't leave the ZIP unopened or add an extra `cache` folder beneath it. Use matching client and server game data; an arbitrary cache from another revision isn't a substitute.

Keep the rest of the repository's `data` directory too. Startup reads `data/luna.jsonc`, definitions, world spawns, packet definitions, RSA keys, and bot data from it. A compiled JAR by itself doesn't contain the complete working server setup.

## Running and connecting

Use a working directory that Luna can write to. JSON saves, generated web-walking data, logs, and other runtime files are stored beneath `data`.

The desktop listener uses TCP port **43594** by default. That port must be free. To log in, you'll also need a compatible Luna client configured for your server's address, port, and RSA public key. [Client Configuration](Client-Configuration) covers that separate step.

**No external database, web server, or proxy is required for the first desktop-client setup.** JSON persistence is the default. MySQL and the optional browser WebSocket transport are separate configurations.

There isn't a verified minimum CPU or RAM specification in the build. Hardware needs depend on the cache, player count, and bot workload. The test task allows a Java heap up to 2 GB; that is a test configuration, not a measured minimum for running the server. Start your first local world with automatic bots disabled, then increase the workload after it works.

Source: [build.gradle.kts](https://github.com/luna-rs/luna/blob/master/build.gradle.kts), [wrapper version](https://github.com/luna-rs/luna/blob/master/gradle/wrapper/gradle-wrapper.properties), [Cache](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/cache/Cache.java), and [server settings](https://github.com/luna-rs/luna/blob/master/data/luna.jsonc).

***
[Continue to Gradle setup.](Gradle-Setup)
