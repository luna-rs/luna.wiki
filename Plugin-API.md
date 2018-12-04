## What is the API?
The API is a set of properties, functions, and classes that provide scripting functionality to scripts. It acts as a bridge between Java and Kotlin, caching interpreted listeners that events will be posted to. This is why every script has to have
```kotlin
import api.*
```
as a top level declaration.

It is located in the plugins/api/ folder. Specific functionality that the API provides for scripts are
* Intercepting events
* Common properties, functions, and ext. functions
* Attribute delegate properties
* Shop function recievers

## Intercepting events
The main event interception function is `on`. It does not terminate events by default
```kotlin
import api.*

// Event will traverse through other pipelines after this.
on(CommandEvent::class) {
    it.plr.sendMessage("Command entered was ${it.name}!")
    // it.terminate()
}
```
You can use `it.terminate()` to terminate the event, or use `condition` which terminates it automatically. After, you can use `run` to run whatever code you want if the condition is satisfied.
```kotlin
import api.*

// Event will NOT traverse through other pipelines after this.
on(PrivateChatEvent::class)
    .condition { !it.name.equals("lare96") }
    .run { it.plr.sendMessage("The private message you received was not from lare96!") }
```
There are also specialized interception functions that provide a performance enhancement (as well as better syntax) when used.
```kotlin
import api.*

button(10) { it.plr.interfaces.close() }

npc2(152) { it.plr.bank.open() }

cmd("mypos", RIGHTS_DEV) { it.plr.sendMessage(it.plr.position) }
```
There are a lot more documented in [EventInterceptionDsl.kt](https://github.com/luna-rs/luna/blob/master/plugins/api/EventInterceptionDsl.kt)

## Properties & Functions
Commonly used constants and fields are available to every script from [FunctionsPredef.kt](https://github.com/luna-rs/luna/blob/master/plugins/api/FunctionsPredef.kt), [ExtFunctionsPredef.kt](https://github.com/luna-rs/luna/blob/master/plugins/api/ExtFunctionsPredef.kt), and [PropertiesPredef.kt](https://github.com/luna-rs/luna/blob/master/plugins/api/PropertiesPredef.kt)

## Attributes
Thanks to delegate properties in [AttributeDsl.kt](https://github.com/luna-rs/luna/blob/master/plugins/api/AttributeDsl.kt), attributes have a specialized syntax when used within scripts.
```kotlin
// Without specialized syntax.
fun someFunction(plr: Player) {
    val attr = plr.attributes.get<Int>("my_attribute")
    attr.set(3)
    someOtherMethod(attr.get())
}

// With specialized syntax
var Player.myAttribute by Attr<Int>("my_attribute")

fun someFunction(plr: Player) {
    plr.myAttribute = 3
    someOtherMethod(plr.myAttribute)
}
```
The extension property can be declared anywhere, even within the API.

## Shops
The shop DSL uses receiver functions detailed in [ShopDsl.kt](https://github.com/luna-rs/luna/blob/master/plugins/api/ShopDsl.kt)

A simple shop declaration looks like so
```kotlin
shop {
    name = "Test Store"
    buy = BuyPolicy.NONE
    restock = RestockPolicy.SLOW
    currency = Currency.COINS
}
```
We can allow our shop to sell items like so
```kotlin
shop {
    name = "Test Store"
    buy = BuyPolicy.NONE
    restock = RestockPolicy.SLOW
    currency = Currency.COINS

    sell {
        item("Abyssal whip") x 10
        item("Dragon scimitar") x 15
        item("Dragon dagger") x 15
        item("Dragon longsword") x 15
        item("Dragon battleaxe") x 15
        item("Lobster", noted = true) x 500
    }
}
```
And finally, we can allow our shop to be opened by an object's first click with an id of 50
```kotlin
shop {
    name = "Test Store"
    buy = BuyPolicy.NONE
    restock = RestockPolicy.SLOW
    currency = Currency.COINS

    sell {
        item("Abyssal whip") x 10
        item("Dragon scimitar") x 15
        item("Dragon dagger") x 15
        item("Dragon longsword") x 15
        item("Dragon battleaxe") x 15
        item("Lobster", noted = true) x 500
    }
    
    open {
        type = TYPE_OBJECT
        id = 50
    }
}
```
***
[Continue to next section.](https://github.com/luna-rs/luna/wiki/Simple-Plugin-Example)