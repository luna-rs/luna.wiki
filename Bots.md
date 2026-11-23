Luna’s autonomous bots are server-controlled players. They have inventories, banks, skills, and equipment. They train, fight, trade, and log in and out as part of the world.

## Enable bots locally

Once your [local world](Getting-Started) runs, give `bots.base_online_count` a small positive value in `data/luna.jsonc` and restart. This sets the scheduler’s baseline. Bots arrive according to their login schedule, and startup can take longer while Luna builds the navigation data. [Server settings](Server-Configuration)

## Follow the code

1. [Bots as players](Bots-as-Players) covers accounts, login, and the in-memory client.
2. [Bot behavior](Bots-Control) covers reflexes, the brain, and coordinators.
3. [Script stack](Bots-Script-Stack) covers queued work, interruptions, and saved state.
4. [Coroutines](Bots-Coroutines) covers waiting and game-thread safety.
5. [Woodcutting example](Bots-Example) follows a bot from choosing a tree to the normal player action.
