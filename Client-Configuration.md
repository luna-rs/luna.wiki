The server runs the game. The client gives you a window into it and sends your clicks back to the server. Start the server first using [Gradle setup](Gradle-Setup), then set up a client to connect to your own world.

## Get the current client

The maintained desktop and browser clients share the [luna-rs/luna-client](https://github.com/luna-rs/luna-client) repository. The public launcher and [browser page](https://luna-rs.github.io/luna-client/) are for playing the hosted Luna world. To work on your own local server, use a client with your own connection settings.

For a desktop development build, install JDK 21 and run:

```text
git clone https://github.com/luna-rs/luna-client.git
cd luna-client
```

Check the connection and RSA settings below before building; the default host and port already target a local server. The current client build checks for two complete settings profiles, but only `client.properties` is tracked in Git. For a local setup, copy that file to the second profile before building. Both profiles will then point at your local world.

Windows PowerShell:

```powershell
Copy-Item -LiteralPath client.properties -Destination 'client (2).properties'
.\gradlew.bat jar
java -jar build/libs/luna-dev.jar
```

Linux/macOS:

```sh
cp client.properties 'client (2).properties'
./gradlew jar
java -jar build/libs/luna-dev.jar
```

These commands run in the **client** repository. The server's `run` task runs in the **server** repository. Keep the server running in its own terminal while you launch the client.

## Connection settings

Edit the client's root `client.properties`. The default local connection is:

```properties
connectHost=127.0.0.1
connectPort=43594
portOffset=0
rsaEnabled=true
```

`connectHost` is the address of the machine running your server. `127.0.0.1` means this machine. The effective TCP port is `connectPort + portOffset`; it must match `game.port` in the server's `data/luna.jsonc`.

The `rsaModulus` and `rsaExponent` values are the server's **public** RSA values. If you change the server's keys, update these too. See [RSA](RSA) for the exact files and format.

Restart the client after changing settings. When running the JAR from `build/libs` in a source checkout, it finds the root properties file in that checkout. A standalone JAR uses the properties file beside it, or its bundled defaults if that file is absent. See [ClientConfiguration](https://github.com/luna-rs/luna-client/blob/master/src/luna/ClientConfiguration.java) for the selection rules.

## Client cache

The desktop client uses `${user.home}/luna/cache` by default. For example, this is `C:\Users\yourname\luna\cache` on Windows. Its packaged bootstrap supplies the six core cache stores. The server has a separate copy in `data/game/cache`; setting up one does not set up the other.

Use a matching cache on both sides. If you are installing a cache manually, copy `main_file_cache.dat` and `main_file_cache.idx0` through `idx4` into the configured cache folder. Avoid an extra nested `cache/cache` directory. See [Downloads](Downloads).

## Browser clients are optional

You do not need Node.js, a website, or a WebSocket listener to run the server with a desktop client.

For browser development, follow the client's [deployment guide](https://github.com/luna-rs/luna-client/blob/master/docs/DEPLOYMENT.md). Browser builds additionally use Node.js 24 and npm. A browser needs a WebSocket endpoint; it cannot connect directly to the desktop TCP port.

Luna can supply a native WebSocket listener through `game.websocket` in `data/luna.jsonc`. It is disabled by default. It serves the same world as desktop TCP, on a different port. Allow the preview website's exact origin, then point the client's `websocketUrl` at that listener. Public HTTPS websites require a `wss://` endpoint through a TLS proxy. The [server transport documentation](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/websocket/package-info.java) explains those settings.

## If the client cannot log in

* Wait for the server's `Luna is now online on port ...` message.
* Check the host and effective port against the server settings.
* If you changed RSA keys, check the public values in the client against the matching server key pair.
* Check that client and server use compatible revision 377 caches and protocol code.
* For a remote server, check its firewall and network access. For a local server, start with `127.0.0.1`.

Source: [client settings](https://github.com/luna-rs/luna-client/blob/master/client.properties), [client build](https://github.com/luna-rs/luna-client/blob/master/build.gradle), and [server login decoder](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/msg/login/LoginDecoder.java).

---
[Continue to the event system.](Events)
