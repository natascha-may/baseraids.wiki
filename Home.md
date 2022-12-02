Baseraids is a mod for the Minecraft Java Edition that adds monster raids on your base that will destroy parts of your base or earn you valuable goods. Raise your defense, secure your base and nexus, fight! The raids are coming.

The mod is currently developed for Minecraft Version 1.16.4 and uses Forge Version 1.16.4-35.1.4. It is planned to be updated to later versions as soon as a certain progression threshold is met.

**WARNING: This mod is in early development. Please backup your save files before using it and don't expect it to work without bugs.**

# Trailer

Watch the trailer on YouTube!

[![Trailer on YouTube](http://img.youtube.com/vi/udE-0x3o3iU/0.jpg)](http://www.youtube.com/watch?v=udE-0x3o3iU "Baseraids Trailer")

# Current state of the project
_Last updated: 2022/12/02 - This information might be out of date._

## The Nexus Block
The mod adds a nexus block that will be the heart of your base and the attacks target.
A slowness debuff forces you to place a nexus block in the world.
A placed nexus gives buffs to players in a range of 30 blocks (much like a beacon) that improve with increasing raid level.

![Image of the nexus block](wiki/res/img/nexus.png)

There can only ever be exactly nexus in the world and the block does not freely drop like other blocks to ensure this.
The mechanism to keep exactly one nexus are not perfect yet and could be buggy. Especially in creative mode, please only place one nexus for your everyone's sake :)

## When do raids take place?

A raid can only start at night.
By default there have to be at least 72000 game ticks (= three minecraft days = 60min real time) between two raids.
This interval can be changed in the [config](Config Options) file using the variable "timeBetweenRaids".
If this time has passed, as soon as the next night starts a raid will be triggered (assuming that the nexus was placed).

There are messages alerting you of the coming raid beforehand, so you can be prepared.
You can also check the remaining time at any moment using a [command](Commands).

You cannot sleep if the next raid is less than one day away.

## Procedure of raids

When a raid starts, depending on the level of the raid, a certain number of different monsters are spawned.
This number might still change after further balancing and the addition of more levels and monsters.
Exact numbers will follow after the first major release.
There are currently three types of monsters included: zombies, skeletons and spiders.

The monsters are spawned randomly at a distance of 40 to 60 blocks from the nexus and immediately start making their way towards the nexus. On their way, they might destroy blocks, especially if they keep them from getting to the nexus.
Once a monster reaches the nexus, it attacks and slowly destroys it.

The time it takes the monsters to destroy blocks depends on the material of the block.
Multiple monsters breaking the same block will destroy it faster (damage stacks).
With the option in the config file "monsterBlockBreakingTimeMultiplier", the time to break blocks can be adjusted to your liking.

When the nexus is destroyed you lose the raid.
You win the raid, if you can kill all attackers or the nexus survives for 3600 ticks (= 3min real time). This time is also configurable in the config file using the variable "maxRaidDuration".

![An active raid](wiki/res/img/raid1.png)
![An active raid](wiki/res/img/raid2.png)
![An active raid](wiki/res/img/raid3.png)
![An active raid](wiki/res/img/raid4.png)

## Raid levels
_Last updated: 2022/10/13 - This information might be out of date._

There are 7 raid levels with increasing number of spawned monsters and reward.

After winning a raid, the raid level will be increased for the next raid and you earn a reward:
A loot chest with different and randomly selected items that get better with a higher raid level.
All players in the world get a short regeneration buff.

After losing a raid, the raid level will be reset to 1.