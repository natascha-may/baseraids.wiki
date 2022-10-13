There are some config options that can be changed by editing the file ".minecraft\saves\<your_world>\serverconfig\baseraids-server.toml" (replace <your_world> with the world for which to change the option).

Here is a list of all options
_Last updated: 2022/10/13 - This information might be out of date._
* enableSoundNexusAmbient<br />
Default value: true<br />
If set to true, the ambient sound of the nexus will be played.
* enableSoundCountdown<br />
Default value: true<br />
If set to true, the sounds during the countdown before a raid will be played.
* timeBetweenRaids<br />
Default value: TODO<br />
Time between two raids in ticks. 10min is 12000, 1min is 1200.<br />
Range: 0 ~ 10000000
* deactivateMonsterNightSpawn <br />
Default value: true<br />
If set to true, the mod deactivates monster spawning at night. They will still spawn in caves.
* enableSoundRaidHeartbeat<br />
Default value: true<br />
If set to true, the heartbeat sound during a raid will be played.
* maxRaidDuration<br />
Default value: 3600<br />
Maximum time a raid can last in ticks. When this limit is reached, the raid is won, because the nexus survived! 1min is 1200<br />
Range: 0 ~ 10000000
* enableSoundWinLose<br />
Default value: true<br />
If set to true, the sounds after winning or losing a raid will be played.
* monsterBlockBreakingTimeMultiplier<br />
Default value: 2<br />
Time it takes the monsters to break a block. Doubling the value will double the time.<br />
Range: 0 ~ 100