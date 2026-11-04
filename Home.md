Welcome to the wiki! Here, you can learn how to get Luna running, write gameplay plugins, and understand the bots that share its world.

Luna is a revision 377 RuneScape game server written in Java and Kotlin. Autonomous player bots train, trade, fight, and progress alongside human players. Start with setup, then work through the systems in the order below.

## Getting started

1. [Getting started](Getting-Started) — what Luna is and how the pieces fit together.
2. [Requirements](Requirements) — Java 21, the cache, and the files you need.
3. [Gradle setup](Gradle-Setup) — clone, configure, build, and run the server.
4. [Client configuration](Client-Configuration) — connect a client to your own world.

## Events and Kotlin plugins

1. [Events](Events) — how something happening in the game reaches a handler.
2. [Writing plugins](Writing-Plugins) — where to start with Kotlin gameplay.
3. [Plugin structure](Plugin-Structure) — scripts, supporting code, and metadata.
4. [Plugin API](Plugin-API) — listeners and useful helpers.
5. [Simple plugin example](Simple-Plugin-Example) — add a small command and run it.

## Bots

1. [Bots](Bots) — an introduction to the design.
2. [Bots as players](Bots-as-Players) — what exists on the server and how it enters the world.
3. [Controlling a bot](Bots-Control) — reflexes, the brain, and choosing work.
4. [The script stack](Bots-Script-Stack) — active tasks, interruptions, and returning to earlier work.
5. [Coroutines and the game thread](Bots-Coroutines) — how waiting fits around server ticks.
6. [A complete example](Bots-Example) — follow an existing behavior from start to finish.

Optional setup pages cover [server settings](Server-Configuration), [IDE setup](IDE-Configuration), [RSA](RSA), and [SQL](SQL-Configuration). The [plugin troubleshooting page](Plugin-Warnings-&-Errors) covers common mistakes.

These pages were checked against the server's default branch at [2a770dccf](https://github.com/luna-rs/luna/commit/2a770dccf3b9de39c3f17a853a9b691d124948bc) on November 4, 2026. Source links use `master` so you can find the current code; the commit records the version used for this rewrite.

Quick links are also on the right-hand sidebar. If you encounter a problem with the wiki, please open a [new issue](https://github.com/luna-rs/luna/issues/new) or let us know on the [Discord server](https://discord.gg/bqkGY7cmVX).

---
[Continue to getting started.](Getting-Started)
