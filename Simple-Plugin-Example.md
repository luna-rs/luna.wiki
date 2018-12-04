Let's use what we've just learned to write a simple plugin. The plugin we're going to write will spawn NPC 520 at (3200, 3200) and make them give the player an item after some dialogue.

All of this can be done nicely in one small script, so let's create one called `niceNpc`. The first thing that all scripts require is the API import, so let's do that
```kotlin
import api.*
```
We want the item they give us to be easily changeable, so lets store them in a property
```kotlin
import api.*
import io.luna.game.model.item.Item

val giftItem = Item(995, 2_000_000) // 2M coins
```
Now lets spawn the NPC. We can do this by intercepting `ServerLaunchEvent` and using a `World` extension function to spawn it.
```kotlin
import api.*
import io.luna.game.event.impl.ServerLaunchEvent
import io.luna.game.model.item.Item

val giftItem = Item(995, 2_000_000) // 2M coins

on(ServerLaunchEvent::class) { world.spawnNpc(520, 3200, 3200) }
```
The NPC is spawned and we have our item declared. Now lets make it so that when we talk to the NPC, he will start a conversation with us and give us the item.
```kotlin
import api.*
import io.luna.game.event.impl.ServerLaunchEvent
import io.luna.game.model.item.Item
import io.luna.game.model.mob.Player

val giftItem = Item(995, 2_000_000) // 2M coins

fun giveGift(plr: Player, id: Int) {
    plr.newDialogue()
        .npc(id, "Hello! How're you doing?")
        .player("Not too bad, just learning some scripting.")
        .npc(id, "And how's that going, pretty well?")
        .player("Yeah! I'm learning a lot.")
        .npc(id, "Well here's a little gift for all your hard work.")
        .give(giftItem)
        .player("Thanks! Guess I'll be going now.")
        .npc(id, "Okay, take care!")
        .open()
}

npc1(520) { giveGift(it.plr, it.npc.id) }

on(ServerLaunchEvent::class) { world.spawnNpc(520, 3200, 3200) }
```
And there you go! All of the functionality detailed is now implemented. We're almost done, we just need a metadata (plugin.toml) file. Create one and add this code to it
```toml
[metadata]
name = "Nice NPC"
description = "A plugin that enables NPC(520) at (3200, 3200) to give free gifts of 2M coins."
version = "1.0"
authors = [
  "<your_name>"
]
```
And finally, replace <your_name> with your name. Build and run the server to test it. Congratulations, you've just developed and installed your very first plugin!
***
[Continue to next section.](https://github.com/luna-rs/luna/wiki/Plugin-Repository)