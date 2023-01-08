_Last updated: 2023/01/08 - This information might be out of date._

There are multiple commands that can make your life with this mod easier and help you in case there are bugs. They can be used to cheat as well, but where is the fun in that?

To use the commands, open the chat and type "/baseraids <your_command>" where you replace <your_command> with a command from the list below.

## Time until raid

The _timeUntilRaid_ commands let you manipulate and query the remaining time until the next raid starts.
Follow up with one of the following words
* _query_: query the remaining time
* _set_: set the time to a specific time
* _subtract_: subtract some amount of time from the remaining time
* _add_: add some amount of time to the remaining time

_set_, _subtract_ and _add_ are followed by a time input with the options
* _min_: time in minutes
* _sec_: time in seconds
* _ticks_: time in game ticks
After specifying the type of time input, follow with a number to finish the command.

### Example commands
* "/baseraids timeUntilRaid query": tells you the remaining time until the next raid
* "/baseraids timeUntilRaid set min 10": sets the remaining time until the next raid to 10min
* "/baseraids timeUntilRaid add sec 30": adds 30 seconds to the remaining time until the next raid

## Level

The _level_ commands let you manipulate and query the level of the next raid.
Follow up with one of the following words
* _query_: query the level of the next raid
* _set_: set the level of the next raid

_set_ is followed by a number that specifies the level to finish the command.

### Example commands
* "/baseraids level query": tells you the level of the next raid
* "/baseraids level set 5": sets the level of the next raid to 5

## Raid

The _raid_ commands let you control the starting and ending of raids.
Follow up with one of the following words
* _start_: starts the raid
* _win_: wins and thereby ends an active raid
* _lose_: loses and thereby ends an active raid

### Example commands
* "/baseraids raid win": ends an active raid and performs all actions that are caused by winning a raid

## Give Nexus

The _giveNexus_ command lets you give a nexus block to a player.<br />
"/baseraids giveNexus <target>" where target is the player(s) to give the nexus to.

## Restore destroyed blocks

The _restoreDestroyedBlocks_ command lets you restore all blocks that were destroyed by the last raid.<br />
"/baseraids restoreDestroyedBlocks"

## Example screenshot
The following screenshot is deprecated.
![Screenshot of entering a command](res/img/commands.png)