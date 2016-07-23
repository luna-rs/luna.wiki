Scala is a very powerful language, and learning it has many benefits even outside of this project.

## Learning Scala
There are tons of resources that you can use to learn basic Scala, some good ones being

- http://www.scala-lang.org/docu/files/ScalaTutorial.pdf
- http://www.tutorialspoint.com/scala/scala_variables.htm
- http://tutorials.jenkov.com/scala/overview.html

Also REPLs that you can use to play around

- https://ideone.com/
- http://www.tryscala.com/
- http://www.scala-repl.org/

## Writing concise code
It's no secret that Java is a verbose language. When integrating with Java code in Scala, its inevitable that some of it trickles in. Various low and high level functions such as aliasing, monkey patching, and implicit conversions are used within `bootstrap.scala` in order to combat this.

For example, `test_plugin.scala` without using `bootstrap.scala` to its fullest

```scala
private val ITEMS = Vector(
  new Item(554, 1000),
  new Item(4151),
  new Item(257, 100),
  new Item(995, 500)
)

private val FILE = File("./data/received_items.txt")
  

world.schedule(new Task(false, 20) {
  override protected def execute(): Unit = {
    if(plr.getRights.equalOrGreater(PlayerRights.ADMINISTRATOR)) {
      plr.queue(new GameChatboxMessageWriter("You are too high of a rank to receive random items."))
    } else {
      val randomItem = ITEMS((ThreadLocalRandom.current.nextDouble * array.length).toInt)
      plr.getInventory.add(randomItem)
      plr.queue(new GameChatboxMessageWriter("You have received a random item from the array."))
    }
    cancel()
})

service.submit(new Runnable {
  override def run = FILE.appendAll(System.lineSeparator, plr.getSession.getHostAddress)
})
```

vs. the exact same code, utilising `bootstrap.scala`

```scala
private val ITEMS = Vector(
  new Item(554, 1000),
  new Item(4151),
  new Item(257, 100),
  new Item(995, 500)
)

private val FILE = File("./data/received_items.txt")


world.scheduleOnce(20) {
  if(plr.rights >=@ RIGHTS_ADMIN) {
    plr.sendMessage("You are too high of a rank to receive random items.")
  } else {
    plr.inventory.add(ITEMS.randomElement)
    plr.sendMessage("You have received a random item from the array.")
  }
}

async {
  FILE.appendAll(System.lineSeparator, plr.address)
}
```
Both are syntactically valid and do the exact same thing, but the second is much unarguably much nicer.

## Conventions
Aside from existing Scala conventions, within Luna the Scala code follows a small additional set of conventions.

- all constants (final fields outside of functions) must be named in UPPER_UNDERSCORE_CASE
- ">>"/">>@" invocations should always be the last thing in a plugin file
- two newlines should be made between each section of a plugin file (imports, * two newlines *, classes, * two newlines *, fields, etc.) 
- all plugin file names should be lower_underscore_case and must end with .scala
- all documentation should begin with /* and end with */

These conventions can be broken in Scala dependency plugins (ie. anything similar to `bootstrap.scala`) if necessary.