Let's get the server running. These commands use Luna's Gradle wrapper from the repository root. There isn't a separate server module to select.

## 1. Clone the repository

Open a terminal in the folder where you want to keep the project, then run:

```text
git clone https://github.com/luna-rs/luna.git
cd luna
```

You should now be in the folder containing `build.gradle.kts`, `gradlew`, `gradlew.bat`, `src`, and `data`. Run the remaining commands from this folder.

## 2. Check Java

Run these commands on Windows, Linux, or macOS:

```text
java -version
javac -version
```

Both should report Java 21. If they don't, select your JDK 21 installation in `JAVA_HOME` and put its `bin` directory on `PATH`. Open a new terminal after changing your environment.

Now check the wrapper.

**Windows PowerShell or Command Prompt:**

```powershell
.\gradlew.bat --version
```

**Linux/macOS:**

```bash
./gradlew --version
```

The wrapper downloads Gradle if needed. Check that it reports Gradle 8.14.1 and a Java 21 JVM. A different Java installation selected by Gradle or your IDE can still cause a build failure even if `java -version` looked right.

## 3. Put the cache in place

Create `data/game/cache`, then extract and copy the six cache files listed on [Requirements](Requirements) directly into it. See [Downloads](Downloads) for the cache download. The files must be in the server clone, even if you already have a cache in the client directory.

Keep the supplied definitions, spawn data, and other files under `data`. The server reads those files at startup as well as the cache.

## 4. Prepare the configuration

Open `data/luna.jsonc` in a text editor.

* Keep `game.serializer` as `"JsonGameSerializer"`. This gets you running without MySQL.
* Check that `game.port`, normally `43594`, isn't already being used by another server.
* Leave `game.websocket.enabled` as `false` for this desktop-client setup.
* Under `bots`, change `base_online_count` from `1500` to `0` for the first run. This disables automatic bot scheduling while you check startup. You can enable a smaller population later.

Keep the rest of the configuration for now. Changing the experience rate, spawn position, runtime mode, or developer account names is optional and explained on [Server Configuration](Server-Configuration).

The supplied RSA files are under `data/net/rsa`. A client must use the matching public key. See [RSA](RSA) when configuring your client or replacing the supplied keys.

## 5. Build the project

**Windows:**

```powershell
.\gradlew.bat build
```

**Linux/macOS:**

```bash
./gradlew build
```

`build` compiles the Java, Kotlin, and Kotlin scripts, packages the project, runs the checks and tests, and creates the application distributions. Look for `BUILD SUCCESSFUL`.

This **doesn't start the server**. A successful build tells you the build tasks passed; it doesn't prove the cache and runtime configuration are ready.

The normal JAR is `build/libs/luna-1.0.jar`. Use the `run` task below for this setup: it supplies the dependency classpath automatically, while the normal JAR isn't a standalone bundle of all dependencies and data.

## 6. Run the server

**Windows:**

```powershell
.\gradlew.bat run
```

**Linux/macOS:**

```bash
./gradlew run
```

`run` compiles anything that needs updating and launches `io.luna.Luna`. It doesn't run the unit tests. Leave this terminal open while the server is running.

Startup loads and decodes the cache, loads the compiled plugins, starts the world services, and runs startup tasks before opening the network listener. With automatic bots enabled, it also regenerates web-walking data at startup, which can take time. That generation is skipped with `base_online_count` set to `0`. Read the output for errors instead of assuming a pause means startup is finished.

The final server message looks like this, with your actual port and elapsed time:

```text
Luna is now online on port 43594 (took 30s).
```

The number of seconds is an example. Wait for the actual `Luna is now online` message. Earlier messages such as `All core services are now running` don't yet mean the listener is ready. Gradle's `run` task stays active, so you won't see its final `BUILD SUCCESSFUL` while the server is still running.

## 7. Connect and stop

Follow [Client Configuration](Client-Configuration) to point a compatible client at this server. For a client running on the same computer, the address is normally `127.0.0.1`; use the configured game port and matching RSA public key. The public beta client's normal endpoint connects to the public world, so it doesn't automatically connect to your new local server.

On a successful login, the current login script sends `Welcome to Luna.` New players start near the configured starting position. Automatic bots won't appear while `base_online_count` is `0`.

Press **Ctrl+C** in the server terminal when you're done. The server has a shutdown hook that requests graceful shutdown and saves players. Let it finish before starting another instance or editing saved data.

## Common setup problems

| Problem | What to check |
| --- | --- |
| `java` or `javac` isn't found | Install the full JDK 21 and check `JAVA_HOME` and `PATH`. |
| `invalid source release: 21`, JVM target errors, or unsupported class version | Check the JVM reported by the wrapper, plus your IDE's Gradle JVM. Use JDK 21 consistently. |
| `Permission denied` when running `./gradlew` | From the repository root, run `chmod +x gradlew`, then try again. |
| Gradle or dependencies won't download | Check internet access and any proxy settings. Retry after fixing the download problem. The wrapper and Maven Central are separate downloads. |
| `data/luna.jsonc` can't be read | Check the working directory and keep the original `data` tree. The filename ends in `.jsonc`, not `.json`. |
| `No index files present`, missing DAT/IDX files, or cache decoding errors | Check the six filenames, direct directory placement, and that the cache is compatible with Luna #377. |
| `Unable to bind Luna's configured network listeners` | Another process may own the port. Stop your other instance or choose a free server port and use the same port in the client. |
| SQL pool or database errors during an initial setup | Restore `game.serializer` to `JsonGameSerializer` unless you're deliberately setting up SQL. See [SQL Configuration](SQL-Configuration). |
| Client can't connect or login fails | Wait for the online message, then check server address, port, client revision, and RSA key pairing. For a remote client, check the network and firewall too. |
| A build, startup task, or plugin fails | Read the first relevant exception and its cause. A later error may be a consequence. See [Plugin Warnings & Errors](Plugin-Warnings-&-Errors) for script problems. |

Source: [Gradle build](https://github.com/luna-rs/luna/blob/master/build.gradle.kts), [Luna entrypoint](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/Luna.java), [startup sequence](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/LunaServer.java), and [login script](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/engine/engine/player/login.kts).

***
[Continue to events.](Events)
