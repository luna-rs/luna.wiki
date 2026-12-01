Use this guide when setting up a Luna server, moving a world to another machine, or choosing which secrets to back up.

## RSA

Luna uses RSA to protect the credentials block in the revision 377 login packet. The public client’s default RSA values match the keys supplied with the server for local development. Generate your own pair before allowing other players to connect. For browser transport over the internet, use WSS with TLS. [Server WebSocket setup](Server-Configuration#browser-transport)

### Generate a pair with JDK 21

Run from the server repository root.

- Windows PowerShell — `.\gradlew.bat rsakeygen`
- Linux or macOS — `./gradlew rsakeygen`

The task writes `rsapriv.json` and `rsapub.json` to `build/rsakeygen/`. Set `-PrsaOutputDir=<path>` to use another directory. The task refuses to overwrite existing keys.

1. Install `rsapriv.json` in the server’s `data/net/rsa/` directory. Keep this file private and out of source control.
2. Copy the new public file’s `modulus` and `exponent` into the client profile as `rsaModulus` and `rsaExponent`. Keep `rsaEnabled=true`.
3. Restart the server and desktop client. Rebuild any distributed client package or browser site that uses the changed profile.

[Client configuration](Client-Configuration) · [Key generation task](https://github.com/luna-rs/luna/blob/master/build.gradle.kts)

## Password hashing

Luna stores account passwords as salted bcrypt hashes in player saves. On login, the server checks the supplied password against the saved hash. The login protocol trims passwords and treats letter case as equivalent.

Set `game.password_strength` in `data/luna.jsonc`. `DEFAULT` uses a bcrypt cost of 8 for new or changed passwords. `LOW` sets the cost to 4 and `HIGH` sets it to 16. Changing this setting affects newly generated hashes. `NONE` disables password verification and is intended for local testing only. [Password settings](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/GameSettings.java)

## IP hashing

Luna records a keyed HMAC-SHA-256 of each player’s last verified login address and uses the same hash for exact-address bans. Equivalent forms of an IP address produce the same hash. The server can still enforce legacy IP bans while you prepare the migration.

### Migrate existing saves and bans

Stop Luna and back up your saves and `data/net/blacklisted_addresses.txt`. Run the migration from the server checkout using the same operating-system account, runtime mode, and IP hashing key as your server.

- Windows PowerShell — `.\gradlew.bat migrateIpAddresses`
- Linux or macOS — `./gradlew migrateIpAddresses`

The task converts legacy addresses in the JSON or MySQL save store selected in `data/luna.jsonc` and in the IP ban file. Run it again to convert any legacy saves restored from an older backup. To target a world in another directory, add `"-PipMigrationWorldDir=/path/to/world"`. That directory must contain the world’s `data/luna.jsonc`. For MySQL, stop any other Luna process that writes to the same database.

### IP hashing key

Luna creates a separate 32-byte key in `.config/luna-security/` under the server account’s home directory if the world has no saved hashes. The file is `ip-hash.key` in production and `development-ip-hash.key` in development. Set `LUNA_IP_HASH_KEY_FILE` to the absolute path to the original key when moving a world or switching runtime modes. Save a restricted backup of the key separately from the world data and keep it out of Git. Luna needs the original key to match existing hashes.

## Bank PIN hashing

Luna computes a keyed HMAC-SHA-256 over the account identifier and four-digit PIN, then stores a salted bcrypt verifier. This applies to active and pending PINs. Older PINs are converted when the player data is loaded and persisted on the next save.

**Starting a new world?** Start Luna as usual. Luna creates `bank-pin.key` in `.config/luna-security/` under the server account’s home directory. In development, the default filename is `development-bank-pin.key`.

**Moving an existing world or switching runtime modes?** Keep the original 32-byte key so players can continue to use their PINs. Set the environment variable to the full path to that key.

- Windows PowerShell — `$env:LUNA_BANK_PIN_KEY_FILE = 'C:\path\to\your.key'`
- Linux or macOS — `export LUNA_BANK_PIN_KEY_FILE='/path/to/your.key'`

Start Luna from the same terminal. If you run it as a service, set `LUNA_BANK_PIN_KEY_FILE` in the service settings and give the service account read access to the file. Save a restricted backup of the key separately from the world data and keep it out of Git.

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
