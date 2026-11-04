Here are the current places to get Luna's source and game cache.

| What you need | Where to get it |
| --- | --- |
| Server source | [luna-rs/luna](https://github.com/luna-rs/luna) |
| Desktop and browser client source | [luna-rs/luna-client](https://github.com/luna-rs/luna-client) |
| Published client and cache downloads | [Client releases](https://github.com/luna-rs/luna-client/releases) |
| Current cache archive | [cache.zip from v0.5.0-alpha](https://github.com/luna-rs/luna-client/releases/download/v0.5.0-alpha/cache.zip) |

The cache is a required server input and is not included in the server Git repository. The linked archive was checked on November 4, 2026. It contains a `cache` folder with the six core stores, along with some client files.

For the server, extract the archive somewhere temporary, create `data/game/cache` in your server checkout, then copy these six files from the extracted `cache` folder directly into it:

```text
data/game/cache/main_file_cache.dat
data/game/cache/main_file_cache.idx0
data/game/cache/main_file_cache.idx1
data/game/cache/main_file_cache.idx2
data/game/cache/main_file_cache.idx3
data/game/cache/main_file_cache.idx4
```

Do not leave them inside `data/game/cache/cache`. The server reads the six stores above; it does not need the archive's sound files, UID, or client preferences. Keep matching stores together from one cache version.

The desktop client's cache lives separately in `${user.home}/luna/cache` by default. See [Client configuration](Client-Configuration) for client builds and connection settings.

---
[Return to requirements.](Requirements)
