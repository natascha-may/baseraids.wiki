Baseraids is a mod for the Minecraft Java Edition that adds monster raids on your base that will destroy parts of your base or earn you valuable goods. Raise your defense, secure your base and nexus, fight! The raids are coming.

The mod is currently developed for Minecraft Version 1.16.4 and uses Forge Version 1.16.4-35.1.4. It is planned to be updated to later versions as soon as a certain progression threshold is met.

**WARNING: This mod is in early development. Please backup your save files before using it and don't expect it to work without bugs.**

# Trailer

Watch the trailer on YouTube!

[![Trailer on YouTube](http://img.youtube.com/vi/udE-0x3o3iU/0.jpg)](http://www.youtube.com/watch?v=udE-0x3o3iU "Baseraids Trailer")

# Some recommendations
_Last updated: 2023/01/08 - This information might be out of date._

I recommend not to play this mod on large servers because it has not been the focus of development to support this yet.
Multiple problems will likely be caused by many players such as an unreasonable amount of monsters (probably causing lags) or too few loot.

I recommend to set the game rule DO_INSOMNIA to false since version 1.16.4-0.0.3.0 so that the vanilla spawning mechanism of phantoms is turned off.
This is because the mod encourages staying up through nights and phantoms were added to raids to give you an alternative way of facing phantoms.

I recommend not to abuse the commands or lack of monster smartness and abilities. Don't make it boring for yourself :)

# Current state of the project
_Last updated: 2023/01/08 - This information might be out of date._

## The Nexus Block
The mod adds a nexus block that will be the heart of your base and the attacks target.
A slowness debuff forces you to place the nexus block in the world.
A placed nexus gives buffs to players in a range of 30 blocks (much like a beacon) that improve with increasing raid level.

![Image of the nexus block](wiki/res/img/nexus.png)

There can only ever be exactly nexus in the world and the block does not freely drop like other blocks to ensure this.
The mechanism to keep exactly one nexus is not perfect yet and could be buggy. Especially in creative mode, please only place one nexus for your everyone's sake :)

## When do raids take place?

By default there have to be at least 72000 game ticks (= three minecraft days = 60min real time) between two raids.
This interval can be changed in the [[Config Options|Config-Options]] file using the variable "timeBetweenRaids".
As soon as this time has passed (and the nexus is placed), a raid will be triggered. 

There are messages alerting you of the coming raid beforehand, so you can be prepared.
You can also check the remaining time at any moment using a [[command|Commands]].

If you set the [[config option|Config-Options]] "enableTimeReductionFromSleeping" to true (default is false), then sleeping will reduce the time until the next raid by the time that passed by sleeping.
Additionally, you cannot sleep if the next raid is in less than half a day.

## Procedure of raids

### Start of a raid
When a raid starts, the starting sound is played and it's suddenly night. 
Depending on the raid level and the number of players on the server, a certain number of different monsters are spawned randomly at a distance of 40 to 60 blocks from the nexus and are trying to find their way towards the nexus.
The number of monsters is still up to change after further balancing and the possible addition of more levels and monsters.
Exact numbers will follow after the first major release.
There are currently seven types of monsters included: zombies, skeletons, spiders, phantoms, zombified piglins, wither skeletons and cave spiders.

### During a raid
On their way towards the nexus, monsters might destroy blocks, especially if they keep them from getting to the nexus.
Once a monster reaches the nexus, it attacks and slowly destroys it.

The time it takes the monsters to destroy blocks depends on the material of the block.
Multiple monsters breaking the same block will destroy it faster (the damage stacks).
With the option in the config file "monsterBlockBreakingTimeMultiplier", the time to break blocks can be adjusted to your liking.

If you don't like that monsters are destroying your blocks, you can use the [[config option|Config-Options]] "restoreDestroyedBlocks". If this option is set to true, all blocks that were destroyed during the raid will be restored afterwards. Alternatively, you can use the [[command|Commands]] "restoreDestroyedBlocks" to manually restore destroyed blocks once.

### End of a raid

The raid ends when
* the nexus is destroyed -> loss
* all attacking monsters are dead -> win
* the nexus survives the maximum raid duration ([[config option|Config-Options]] "maxRaidDuration", default 3600 ticks = 3min) -> win

When a raid ends, all remaining attacking monsters are despawned. The daytime is reset to the daytime from before the raid.
When the raid was won, a loot chest is placed on top of the nexus block (future changes planned) containing some reward for winning.
The reward depends on random chance, the raid level and the amount of players on the server.
When the raid was won, all players in the world get a short regeneration buff.

![An active raid](wiki/res/img/raid1.png)
![An active raid](wiki/res/img/raid2.png)
![An active raid](wiki/res/img/raid3.png)
![An active raid](wiki/res/img/raid4.png)

## Raid levels
_Last updated: 2023/01/08 - This information might be out of date._

There are 10 raid levels with increasing number of spawned monsters and reward.

After winning a raid, the raid level will be increased for the next raid (after the highest level it will remain the same).
After losing a raid, the raid level will be reset to 1.