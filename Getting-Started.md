Run the open-source server and connect a client on the same computer. You’ll need Git, **JDK 21**, internet access for the first build, and your own compatible **revision 377 cache**. You can find the reccommended cache for luna [here](https://github.com/luna-rs/luna-client/releases) or on [OpenRS2](https://archive.openrs2.org/caches). The repository includes the Gradle wrapper.

## 1. Clone the server

```sh
git clone https://github.com/luna-rs/luna.git
cd luna
java -version
javac -version
```

Both Java commands should report version 21. If Gradle selects a different JVM, point `JAVA_HOME` at your JDK 21 installation. Run the server commands from the clone root so Luna can find `data/`.

## 2. Add the cache

Create `data/game/cache/`. Extract your cache archive and place these six matching files directly in that folder.

```text
main_file_cache.dat
main_file_cache.idx0
main_file_cache.idx1
main_file_cache.idx2
main_file_cache.idx3
main_file_cache.idx4
```

The public source repositories omit the cache. Keep all six files from the same cache and keep the rest of the server’s `data/` directory in place. See [Downloads](Downloads) for the current source and game links.

## 3. Configure and start the server

Open `data/luna.jsonc`. For your first run, set `bots.base_online_count` to `0` to skip automatic bot logins and bot navigation generation. Keep `game.serializer` set to `"JsonGameSerializer"` and the desktop listener on `127.0.0.1:43594`. JSON saves work without a database.

Switching to `PRODUCTION`? Check the [Bank PIN key setup](Security#bank-pin-hashing) before you start.

Run one of these commands and wait for `Luna is now online on port 43594`.

- Windows PowerShell — `.\gradlew.bat run`
- Linux or macOS — `./gradlew run`

## 4. Connect and stop

[Build and connect the public client](Client-Configuration) using a ZIP of the same cache stores. Use a local test account. When you’re done, press **Ctrl+C** in the server terminal and let it finish shutting down before restarting.

## Build and troubleshoot

- Run `.\gradlew.bat build` on Windows or `./gradlew build` on Linux/macOS to compile, package, and run the checks. Keep the cache in place for tests that load world data.
- If Java compilation fails, check the JVM reported by the wrapper with `--version`. If Luna can’t find its config or cache, check your working directory and the six filenames.
- If port `43594` is busy, choose a free `game.port` and change the client’s `connectPort` to match. If login fails, check the address, revision, and [RSA settings](Security#rsa).

[Build configuration](https://github.com/luna-rs/luna/blob/master/build.gradle.kts) · [Server configuration file](https://github.com/luna-rs/luna/blob/master/data/luna.jsonc)
