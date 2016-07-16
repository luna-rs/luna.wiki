The Scala plugin system is event-based. It consists of the following 

- Bootstraps (`PluginBootstrap`, `bootstrap.scala`)
- Event model (`Event`, `EventListener`, `EventListenerPipeline`, `EventListenerPipelineSet`)
- Plugin manager (`PluginManager`)
- Hotfixer (`Hotfixer`)

They are interdependent, and each serve a unique purpose.

## Bootstraps
There are two different bootstraps, one written in Java (`PluginBootstrap`) and one in Scala (`bootstrap.scala`).

The Java implementation (`PluginBootstrap`) loads and caches every single file along with the contents of the file in the "./plugin/" directory and sub-directories. It then interprets Scala plugin dependencies (which includes `bootstrap.scala`), followed by actual Scala plugins.

The Scala implementation (`bootstrap.scala`) is a lot more complicated. It is **always** the first chunk of Scala code to be interpreted. Its job is to build the DSL through aliases, monkey patching, implicit conversions, and other high-level operations (see ["Writing concise code"](https://github.com/lare96/luna/wiki/Writing-Plugins#writing-concise-code)). But most importantly, its job is also to add event listeners to pipelines

Take for example, this plugin: `test_plugin.scala`
```scala
val array = Array(1, 2, 3, 4, 5)

>>[PickupItemEvent] { (msg, plr) =>
  log(s"Lets count to five: ${array.mkString(", ")}") // "Lets count to five: 1, 2, 3, 4, 5"

  log(s"Lets count backwards now: ${array.reverse.mkString(", ")}") // "Lets count backwards now: 5, 4, 3, 2, 1"
}
```

The ">>" you see is short form for "intercept" and is actually us invoking a method from the `bootstrap.scala` (which is why `bootstrap.scala` has to be interpreted first, all plugins depend on it). When Scala plugins are evaluated, all ">>" and ">>@" method invocations are converted to `EventListener` and added to a `EventListenerPipeline` by `bootstrap.scala`.

## Event model
To be brief, the event model allows us to send out various events that can be intercepted by Scala code.

For example, in Java
```java
@Override
public Event read(Player player, GameMessage msg) throws Exception {
    int y = msg.getPayload().getShort(false, ByteOrder.LITTLE);
    int id = msg.getPayload().getShort(false);
    int x = msg.getPayload().getShort(false, ByteOrder.LITTLE);

    checkState(id < 0 || id >= ItemDefinition.DEFINITIONS.size(), "invalid item id");
        
    // We are sending the event that Scala plugins will intercept from here!
    return new PickupItemEvent(x, y, id);
}
```

Then, in Scala we can intercept the event
```scala
>>[PickupItemEvent] { (msg, plr) =>
  val id = msg.getId
  val x = msg.getX
  val y = msg.getY

  plr.sendMessage(s"You just picked up an item with an id of $id at ($x, $y)")
}
```

For a more complicated explanation: an `EventListener` is contained within an `EventListenerPipeline` with other listeners listening for events of the same type. All pipelines are contained with an `EventListenerPipelineSet` regardless of event type.

When you send an `Event`, the `EventListenerPipeline` matching the type of event is retrieved and the event is sent through the pipeline to every single `EventListener`.

Plugin manager
---------------
The `PluginManager` provides an abstraction layer over the `EventListenerPipelineSet`. It allows for events to be sent through pipelines so that they can be intercepted by Scala plugins.

Hotfixer
----------
Hotfixing is reloading plugins for real-time updating. The server does not have to be rebuilt and restarted in order for plugins to be updated.

The entire process is done asynchronously so it doesn't interfere with gameplay. It can be done through a command, "::hotfix".
