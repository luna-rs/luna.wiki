Luna is a RuneScape #377 game server written in Java and Kotlin. It runs the game world, accepts connections from a compatible client, and processes players, NPCs, and autonomous player bots.

This section will explain how to get started setting up Luna. We'll use the command line first, so you don't need an IDE to get the server running.

## What are we setting up?

There are three separate pieces:

* **The server** is this repository. It owns the world and game rules.
* **The cache** contains the #377 game data. The server reads it to load things like maps, items, NPCs, and objects. It isn't included in a server clone.
* **The client** is the program you use to log in and play. It is maintained in [luna-client](https://github.com/luna-rs/luna-client).

Building the server compiles the code and checks the project. Running the server starts the world and its network listener. These are separate steps, and we'll show both.

## Where do I start?

Follow these pages in order:

1. [Requirements](Requirements): install Java and collect the files the server needs.
2. [Gradle Setup](Gradle-Setup): clone Luna, prepare the cache and configuration, build, and run.
3. [Events](Events): see how something happening in the game reaches a listener.
4. [Writing Plugins](Writing-Plugins): add a small piece of gameplay with Kotlin.
5. [Bots](Bots): understand what a bot is to the server and what controls it.

You can come back to [Server Configuration](Server-Configuration), [Client Configuration](Client-Configuration), [RSA](RSA), and [IDE Configuration](IDE-Configuration) when you need them. A database and an IDE are optional for the first run.

***
[Continue to requirements.](Requirements)
