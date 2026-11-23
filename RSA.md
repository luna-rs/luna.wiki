Luna uses RSA for the revision 377 login packet. The public client’s default RSA values match the keys supplied with the server for local development. Generate your own pair before allowing other players to connect.

## Generate a pair with JDK 21

Run from the server repository root.

- Windows PowerShell — `.\gradlew.bat rsakeygen`
- Linux or macOS — `./gradlew rsakeygen`

The task writes `rsapriv.json` and `rsapub.json` to `build/rsakeygen/`. Set `-PrsaOutputDir=<path>` to use another directory. The task refuses to overwrite existing keys.

1. Install `rsapriv.json` in the server’s `data/net/rsa/` directory. Keep this file private and out of source control.
2. Copy the new public file’s `modulus` and `exponent` into the client profile as `rsaModulus` and `rsaExponent`. Keep `rsaEnabled=true`.
3. Restart the server and desktop client. Rebuild any distributed client package or browser site that uses the changed profile.

[Client configuration](Client-Configuration) · [Key generation task](https://github.com/luna-rs/luna/blob/master/build.gradle.kts)
