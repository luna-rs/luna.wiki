Use the [public Luna client source](https://github.com/luna-rs/luna-client) with the server you started in [Run Luna locally](Getting-Started). Its default profile connects to `127.0.0.1:43594`. The Luna 2006 website provides the player downloads for the hosted game. [Luna 2006](https://luna2006.rs/)

## Desktop

Clone the client into a separate folder. Use JDK 21 and a ZIP containing the same six cache stores you used for the server. The ZIP may contain a folder around the stores.

```powershell
git clone https://github.com/luna-rs/luna-client.git
cd luna-client
.\gradlew.bat jar verifyClientJar "-PcacheZip=C:/path/to/cache.zip"
java -jar build/libs/luna-dev.jar
```

On Linux and macOS, use `./gradlew` and replace the example ZIP path. Keep the server running in its own terminal.

The client reads `client.properties` in its checkout when launched there. Change `connectHost` and `connectPort` if you changed the server endpoint. Keep `portOffset=0` for the local setup. If you generated your own server key, update `rsaModulus` and `rsaExponent` from the matching public key. [RSA setup](Security#rsa)

The client keeps its own cache in `${user.home}/luna/cache` by default. To keep a test client’s cache separate from an existing installation, set `cacheDirectory` to a dedicated path ending in `luna/cache` before building. [Client build and configuration](https://github.com/luna-rs/luna-client#local-development)

## Browser

Follow the client repository’s browser build and local preview instructions. The default preview listens on `127.0.0.1:8090` and bridges `/game` to the server’s desktop TCP listener. For the server’s optional native WebSocket listener and HTTPS hosting, see [Server settings](Server-Configuration#browser-transport). [Client browser setup](https://github.com/luna-rs/luna-client#browser-client)
