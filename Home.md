Baseraids is a mod for the Minecraft Java Edition that adds monster raids on your base that will destroy parts of your base or earn you valuable goods. Raise your defense, secure your base and nexus, fight! The raids are coming.

The mod is currently developed for Minecraft Version 1.16.4 and uses Forge Version 1.16.4-35.1.4. It is planned to be updated to later versions as soon as a certain progression threshold is met.

**WARNING: This mod is in early development. Please backup your save files before using it and don't expect it to work without bugs.**

# Vision of the mod
The following text describes the idea of what the mod should be in the future and **NOT the current state of the mod.**

The mod adds a nexus block that will be the heart of your base and the attacks target. A significant debuff forces you to place a nexus block in the world.

Every third night (or differently balanced time interval that is also configurable) a raid will happen. There are chat messages alerting you of the coming raid beforehand, so you can be prepared.

When a raid starts, depending on the level of the raid, a certain number of different monsters are spawned. The levels might be themed, for example there could be a level called "arachnophobia" that only spawns spiders and cave spiders.
The monsters are spawned randomly at a certain distance from the nexus and immediately start making their way towards the nexus. On their way, they might destroy blocks, especially if they keep them from getting to the nexus.
Some monters might get extra items and functions like a water bucket that they can use on lava in order to pass it or a block to build their way towards the nexus.
Once a monster reaches the nexus, it attacks and slowly destroys it.

You lose a raid, if the nexus is destroyed.
You win a raid, if you can kill all attackers or the nexus survives for long enough (config setting). 
After winning a raid, the raid level will be increased for the next raid and you earn a reward:
A loot chest with different and randomly selected items that get better with a higher raid level.
After losing a raid, the raid level will be reset to 1.
There are a number of raid levels (maybe 15?) of increasing difficulty and reward.

After you have defended the highest raid level, you will be able to avoid raids.

The mod also removes monster spawning at night, but not in caves. This effect can be deactivated.

# Current state of the project
_Last updated: 2022/10/08 - This information might be out of date._

The mod adds a nexus block that will be the heart of your base and the attacks target. A significant debuff forces you to place a nexus block in the world. Once the nexus is placed, it gives a buff to players in a range of 30 blocks (much like a beacon) that changes based on the current raid level.

A raid occurs by default every 72000 game ticks (= three minecraft days = 60min real time), but only at night. This interval can be changed in the config file using the variable "timeBetweenRaids". There are chat messages alerting you of the coming raid beforehand, so you can be prepared.
You can check the remaining time at any moment using a [command](#commands).

When a raid starts, depending on the level of the raid, a certain number of different monsters are spawned. This number might still change after further balancing.
The monsters are spawned randomly at a distance of 50 blocks from the nexus and immediately start making their way towards the nexus. On their way, they might destroy blocks, especially if they keep them from getting to the nexus.
Once a monster reaches the nexus, it attacks and slowly destroys it. The time it takes to destroy blocks might still change after further balancing and can be changed in the config file using the option "monsterBlockBreakingTimeMultiplier".

You lose a raid, if the nexus is destroyed.
You win a raid, if you can kill all attackers or the nexus survives for 3600 ticks (= 3min real time). This time is also configurable in the config file using the variable "maxRaidDuration".

After winning a raid, the raid level will be increased for the next raid and you earn a reward:
A loot chest with different and randomly selected items that get better with a higher raid level.
This reward might still change after further balancing.
All players in the world get a short regeneration buff.
After losing a raid, the raid level will be reset to 1.
There are seven raid levels of increasing difficulty and reward.

There are currently three types of monsters included: zombies, skeletons and spiders.

# Commands
_Last updated: 2022/07/19 - This information might be out of date._

There are multiple commands that can make your life with this mod easier and help you in case there are bugs. They can be used to cheat as well, but where is the fun in that?

To use the commands, open the chat and type "/baseraids <your_command>" where you replace <your_command> with a command from the list below.

### List of all commands
_Last updated: 2022/07/19 - This information might be out of date._

* startRaid: instantly starts a raid, no restrictions
* winRaid: simulates that you won a raid. This will also end an active raid as you would expect.
* loseRaid: simulates that you lost a raid. This will also end an active raid as you would expect.
* getTimeUntilRaid: sends you a message with the remaining time until the next raid starts
* getLevel: sends you a message with the level of the next raid
* giveNexus: allows you to give the nexus to a target player