Edit `data/luna.jsonc` from the server repository root and restart Luna after changing it. The file describes each setting alongside its default. [Configuration file](https://github.com/luna-rs/luna/blob/master/data/luna.jsonc)

| Setting | What it controls |
| --- | --- |
| `game.bind_address` and `game.port` | TCP endpoint. The default `127.0.0.1:43594` keeps it on the local machine. |
| `game.runtime_mode` | `DEVELOPMENT` is the default for local work. `PRODUCTION` selects the server’s live-mode behavior. |
| `game.developer_usernames` | Account names granted developer rights at login. Set this list for your own world before allowing other people to connect. |
| `game.starting_position` | Starting tile for new players and bots, also used for death respawns and safety fallbacks. The shipped coordinates are `3222, 3219` in Lumbridge. |
| `game.experience_multiplier` | Player XP multiplier. The shipped value is `5.0`. |
| `game.autosave_minutes` | Time between autosaves. A value of zero disables periodic autosaves. |
| `bots.base_online_count` | Baseline for the bot population scheduler. The shipped value is `500`. Use `0` for the first run, then try a small positive value to test bots. |

Before exposing your world to other players, install a fresh [RSA key pair](Security#rsa) and review account privileges.

## Bank PIN key

See [Bank PIN hashing and key setup](Security#bank-pin-hashing).

## Saves

`JsonGameSerializer` is the default. It creates `data/game/saved_players/` and `data/game/bots/saved_bots/` as needed. Back up your data before changing persistence. See [SQL configuration](SQL-Configuration) for the current MySQL schema limitation.

## Browser transport

The public client’s local browser preview can bridge to the TCP listener. For native browser connections, enable `game.websocket.enabled` and point the client’s `websocketUrl` at that separate listener. It defaults to port `43595` and path `/game`. Add the site’s exact origin to `allowed_origins`.

For an HTTPS site, use a `wss://` endpoint through a TLS proxy or tunnel and keep the internal listener on loopback when the proxy is local. The game listener handles the connection while your site serves the client files. [Server WebSocket guide](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/websocket/package-info.java)
