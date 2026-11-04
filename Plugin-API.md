## What is the API?

The API is a set of properties, functions, and classes that provide scripting functionality. It acts as a bridge between the Java engine and Kotlin content.

`import api.predef.*` brings common functions and properties into scope, including `on`, `cmd`, `world`, and the `RIGHTS_*` values. Other helpers have their own imports. For example, player and world extensions live in `api.predef.ext`, shop builders in `api.shop.dsl`, and drop tables in `api.drops`.

## Event listeners and matchers

These functions use event receivers, which means that the body has direct access to the event's properties. In a `LoginEvent` handler, `plr` is the player who logged in:

```kotlin
import api.predef.*
import io.luna.game.event.impl.LoginEvent

on(LoginEvent::class) {
    plr.sendMessage("You have just logged in! Welcome!")
}
```

This is a content-script fragment, after its package declaration. A filter adds a condition:

```kotlin
on(LoginEvent::class)
    .filter { plr.rights >= RIGHTS_DEV }
    .then { plr.sendMessage("Developer account logged in.") }
```

For events with dedicated matchers, helpers such as `cmd("wikiguide")` or `npc2(551)` look up handlers by a key rather than checking every possible handler. The current matcher stores a list for each key, so several registrations for the same key all run in registration order. Avoid accidental duplicate handlers, particularly ones that give items or start actions.

Neither a filter nor a successful match terminates event traversal. See [Events](Events) for priorities, controller checks, and threading. The current declarations are in [`EventPredef.kt`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/predef/EventPredef.kt), [`InterceptFilter.kt`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/event/dsl/InterceptFilter.kt), and [`Matcher.kt`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/event/Matcher.kt).

## Attribute delegates

Attributes are temporary (transient) or permanent (persistent) values assigned to a player or another object that supports attributes. Delegates allow us to access attributes as if they were properties.

Put shared declarations in a supporting `.kt` file. For example:

```kotlin
package game.content.wikiGuide

import api.attr.*
import io.luna.game.model.mob.Player

var Player.guideVisits by Attr.int().persist("wiki_guide_visits")
val Player.guideDelay by Attr.timeSource()

fun visitGuide(player: Player) {
    if (player.guideDelay.ready(3)) {
        player.guideVisits++
        player.sendMessage("Guide visits: ${player.guideVisits}")
    }
}
```

`Attr.int()` starts at zero. `persist(...)` gives that attribute a save key; without it, the value is temporary. Persistent keys must be unique, lowercase, nonempty, and contain neither whitespace nor `@`. Saving also depends on the configured player serializer; a passive serializer doesn't save characters.

`Attr.timeSource()` creates a per-player cooldown. `ready(3)` succeeds immediately for a new timer, then resets and starts it when it succeeds. Further calls need three game ticks to pass. This measures game ticks, not milliseconds. It replaces the old wiki's `Stopwatch("key")` example.

See [`Attr`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/attr/Attr.kt), [`AttributeDelegate`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/attr/AttributeDelegate.kt), and [`TimeSource`](https://github.com/luna-rs/luna/blob/master/src/main/java/io/luna/game/action/TimeSource.java).

## Shop building

The shop API uses receiver functions to keep a shop declaration compact. The current entry point is `ShopHandler.create`:

```kotlin
import api.shop.dsl.ShopHandler
import io.luna.game.model.item.shop.BuyPolicy
import io.luna.game.model.item.shop.Currency
import io.luna.game.model.item.shop.RestockPolicy

ShopHandler.create("Test Store") {
    buy = BuyPolicy.NONE
    restock = RestockPolicy.SLOW
    currency = Currency.COINS

    sell {
        "Hammer" x 10
        noted { "Lobster" x 50 }
    }
}
```

This fragment belongs in a content script. `buy` controls which items the shop buys from players; `sell` lists the shop's initial stock. The item names must match loaded definitions. The builder registers the shop when its block finishes.

To open a shop from an interaction, add an `open` block. Its properties are lists, so the syntax is `npc2 += npcId`, using the actual NPC ID for your shop. Check that the chosen NPC option is the one the client displays. Don't copy an existing shop's opening handler unless you mean to add another handler for that interaction.

See the real [`Varrock Swordshop`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/npc/spawn/varrock/shopKeeper.kts) for a complete declaration, and [`ShopReceiver`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/shop/dsl/ShopReceiver.kt) for the available settings.

## Drop tables

Drop tables describe possible item rewards and their chances. Luna uses them for NPC drops and content such as the crystal chest. The old `lootTable`, `rarity`, and `pick` examples have been replaced by the current `api.drops` API.

For a small table:

```kotlin
import api.drops.DropTableHandler
import api.predef.*
import api.predef.ext.of

val rewardTable = DropTableHandler.createSimple {
    "Coins" x 10 chance ALWAYS
    "Hammer" x 1 chance (1 of 2)
}
```

`x` supplies the quantity, and `chance` supplies the odds. `1 of 2` means one in two. This table always includes the coins when rolled, and may include the hammer. `noted { ... }` is available inside the item block for items that have a noted version.

`rewardTable.roll(plr, null)` returns the rolled items, with the player as the reward recipient's context and no source entity. It doesn't put them in the player's inventory. The content awarding a reward must handle inventory space and delivery itself.

A simple table returns all always-dropped entries plus at most one selected probabilistic entry. Use a merged table when you need several tables rolled together. See [`DropTable`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/drops/DropTable.kt), [`DropTableHandler`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/api/api/drops/DropTableHandler.kt), and the existing [`CrystalChestDropTable`](https://github.com/luna-rs/luna/blob/master/src/main/kotlin/game/game/content/crystalChest/CrystalChestDropTable.kt) for more involved examples.

***
[Continue to a complete plugin example.](Simple-Plugin-Example)
