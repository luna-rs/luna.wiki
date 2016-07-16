Writing Scala plugins is quick and easy once you get the hang of things. Before you start writing, it's important to understand a few vital things though.

Learning Scala
----------------
There are tons of resources that you can use to learn basic Scala, some good ones being

(links)

Writing concise code
-----------------------------------------------------
Before writing any Scala code, you should take a long look at "bootstrap.scala" in order to see what is available to you. This can drastically change your code.

ex.

// Using Scala normally (without taking advantage of bootstrap.scala)
val array = Array(1, 2, 3, 4, 5, 6, 7, 8)
  
world.schedule(new Task(false, 20) {
  override protected def execute() = {
    val randomNumber = array((ThreadLocalRandom.current.nextDouble * array.length).toInt)
    plr.queue(new GameChatboxMessageWriter(s"Your random number from the array is $randomNumber!"))
  
    if(plr.getRights.equalOrGreater(PlayerRights.MODERATOR)) {
      plr.queue(new InfoMessageWriter("You are a moderator."))
    }
    cancel()
  })
}

// Using Scala as an embedded DSL (taking advantage of bootstrap.scala)
val array = Array(1, 2, 3, 4, 5, 6, 7, 8)
  
world.scheduleOnce(20) {
  plr.sendMessage(s"Your random number from the array is ${array.randomElement}!")
  
  if(plr.rights >=@ RIGHTS_MOD) {
    plr.sendMessage("You are a moderator")
  }
}

This was done through what I call "aliasing," which is basically just making code more concise through functions...

// code snippet from bootstrap.scala
@inline val RIGHTS_PLAYER = PlayerRights.PLAYER
@inline val RIGHTS_MOD = PlayerRights.MODERATOR
@inline val RIGHTS_ADMIN = PlayerRights.ADMINISTRATOR
@inline val RIGHTS_DEV = PlayerRights.DEVELOPER


And monkey patching, which is adding functions to existing "closed" classes

// code snippet from bootstrap.scala
implicit class PlayerRightsImplicits(rights: PlayerRights) {
  // We use '@' to distinguish from the 'normal' operators, but they mean the same thing.
  def <=@(other: PlayerRights) = rights.equalOrLess(other)
  def >=@(other: PlayerRights) = rights.equalOrGreater(other)
  def >@(other: PlayerRights) = rights.greater(other)
  def <@(other: PlayerRights) = rights.less(other)
  def ==@(other: PlayerRights) = rights.equal(other)
}

Conventions
-------------
Aside from the existing Scala conventions, the Luna implementation of Scala follows its own strict (small) set of conventions, some of which override the Scala conventions 

- all constants must be in UPPER_UNDERSCORE_CASE
- fields then classes then methods then ">>"/">>@" in that specific order (does not apply to dependencies)
  - two indentations between EACH section
  -> code
    // Correct!
    val SOME_FIELD = Vector(1, 2, 3, 4, 5)
	
	
	class SomeClass(val arrayList: Vector[Int])
	
	
	def someMethod(someClass: SomeClass) = someClass.arrayList.foreach(printlnt)
	
	
	>>[SomeEvent] { (msg, plr) => someMethod(new SomeClass(SOME_FIELD)) }
  <- code
- all Scala plugin file names must be lower_underscore_case