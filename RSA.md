## Why is RSA important?

RSA is used during login to encrypt the block containing the username, password, and ISAAC seed. The client encrypts it with a public key, and the server decrypts it with the matching private key.

The checked-in pair is enough to try an isolated local server. Generate your own pair before opening a server to other people. A private key published in a repository is already public knowledge.

## Which values go where?

The server reads `data/net/rsa/rsapriv.json`. Its format is:

```json
{
  "modulus": "YOUR_DECIMAL_MODULUS",
  "exponent": "YOUR_DECIMAL_PRIVATE_EXPONENT"
}
```

Those placeholders describe the format; they are not a usable key. Both fields contain decimal numbers stored as JSON strings.

The server repository also contains `data/net/rsa/rsapub.json` as the matching public record. The current client reads its public values from `client.properties`, rather than automatically loading that JSON file:

```properties
rsaEnabled=true
rsaModulus=YOUR_DECIMAL_MODULUS
rsaExponent=YOUR_DECIMAL_PUBLIC_EXPONENT
```

Use the same modulus on both sides. The client gets the public exponent; the server gets the private exponent. Keep the private file out of client builds, websites, and public commits.

## Generate a pair with JDK 21

Stop your local server and back up its current `rsapriv.json` and `rsapub.json`. The following example overwrites both files. Run `jshell` from the **server repository root** and paste this block. JShell comes with the JDK and accepts the same input on Windows, Linux, and macOS.

```java
/set feedback silent
import java.security.*;
import java.security.interfaces.*;
import java.nio.file.*;
var generator = KeyPairGenerator.getInstance("RSA");
generator.initialize(1024);
var pair = generator.generateKeyPair();
var privateKey = (RSAPrivateKey) pair.getPrivate();
var publicKey = (RSAPublicKey) pair.getPublic();
Files.createDirectories(Path.of("data/net/rsa"));
Files.writeString(Path.of("data/net/rsa/rsapriv.json"), "{\"modulus\":\"" + privateKey.getModulus() + "\",\"exponent\":\"" + privateKey.getPrivateExponent() + "\"}\n");
Files.writeString(Path.of("data/net/rsa/rsapub.json"), "{\"modulus\":\"" + publicKey.getModulus() + "\",\"exponent\":\"" + publicKey.getPublicExponent() + "\"}\n");
/exit
```

This uses the 1024-bit key size used by Luna's existing [key generator](https://github.com/luna-rs/rsakeygen/blob/master/src/io/luna/net/rsa/RSAKeyPair.java). Open the newly generated **public** JSON file and copy its `modulus` and `exponent` into the client's `rsaModulus` and `rsaExponent`. Then restart the server and client together. Rebuild browser client outputs after changing their selected properties profile.

The old RSAKeyGen source writes TOML files and uses JavaFX. A TOML file cannot be made into the JSON format above by changing its extension. If you use that older tool, transfer the numeric values into the current formats explicitly.

## If login breaks after a key change

Check that you updated the client profile you actually launch. A different packaged client or an old browser build can still contain the old public values. Also check that the server was restarted: its login decoder loads the private values into static fields.

Source: [LoginDecoder](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/net/msg/login/LoginDecoder.java), [ClientConfiguration](https://github.com/luna-rs/luna-client/blob/master/src/luna/ClientConfiguration.java), and [client settings](https://github.com/luna-rs/luna-client/blob/master/client.properties).

---
[Continue to client configuration.](Client-Configuration)
