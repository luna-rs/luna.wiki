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

Before exposing your world to other players, install a fresh [RSA key pair](RSA) and review account privileges.

## Bank PIN key

**Starting a new world?** Start Luna as usual. By default, current builds create `bank-pin.key` in `.config/luna-security/` in the server account’s home folder.

**Switching an existing world to production?** If players already have Bank PINs, keep the original key so their PINs still work. In development, the default key is `development-bank-pin.key` in the same folder. Use the command for your system and replace the example path with the full path to your existing key.

- Windows PowerShell — `$env:LUNA_BANK_PIN_KEY_FILE = 'C:\path\to\your.key'`
- Linux or macOS — `export LUNA_BANK_PIN_KEY_FILE='/path/to/your.key'`

Start Luna from the same terminal. If you run it as a service, set `LUNA_BANK_PIN_KEY_FILE` in the service settings and make sure the service can read the file. Keep a private backup of the key with your world saves and keep it out of Git.

<details>
<summary>Creating a key for an older server build</summary>

Some older builds ask you to create the key yourself. For a new world, run the example for your system, then start Luna from the same terminal. Each example creates the 32-byte file Luna expects and leaves any existing key alone.

**Windows PowerShell**

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $key = Join-Path $env:USERPROFILE '.config\luna-security\bank-pin.key'
    New-Item -ItemType Directory -Force -Path (Split-Path -Parent $key) | Out-Null
    $bytes = New-Object byte[] 32
    $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
    try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
    $file = [System.IO.File]::Open($key, [System.IO.FileMode]::CreateNew)
    try { $file.Write($bytes, 0, $bytes.Length) } finally { $file.Dispose() }
    $env:LUNA_BANK_PIN_KEY_FILE = $key
}
```

**Linux or macOS**

```sh
key="$HOME/.config/luna-security/bank-pin.key"
(umask 077; set -C; mkdir -p "$(dirname "$key")" && openssl rand 32 > "$key") &&
    export LUNA_BANK_PIN_KEY_FILE="$key"
```

</details>

## Saves

`JsonGameSerializer` is the default. It creates `data/game/saved_players/` and `data/game/bots/saved_bots/` as needed. Back up your data before changing persistence. See [SQL configuration](SQL-Configuration) for the current MySQL schema limitation.

## Browser transport

The public client’s local browser preview can bridge to the TCP listener. For native browser connections, enable `game.websocket.enabled` and point the client’s `websocketUrl` at that separate listener. It defaults to port `43595` and path `/game`. Add the site’s exact origin to `allowed_origins`.

For an HTTPS site, use a `wss://` endpoint through a TLS proxy or tunnel and keep the internal listener on loopback when the proxy is local. The game listener handles the connection while your site serves the client files. [Server WebSocket guide](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/websocket/package-info.java)
