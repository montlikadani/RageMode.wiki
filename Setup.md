## How do I start setting up the game?
Here you find all the information about setting up the game. The game must be set up with the following commands:

### Index
- [adds a game](https://github.com/montlikadani/RageMode/wiki/Setup#adds-a-game)
- [sets a lobby](https://github.com/montlikadani/RageMode/wiki/Setup#sets-a-lobby)
- [sets lobby delay](https://github.com/montlikadani/RageMode/wiki/Setup#sets-lobby-delay)
- [adds spawn points](https://github.com/montlikadani/RageMode/wiki/Setup#adds-spawn-points)
- [sets game time](https://github.com/montlikadani/RageMode/wiki/Setup#sets-game-time)
- [sets global messages](https://github.com/montlikadani/RageMode/wiki/Setup#sets-global-messages)
- [sets actionbar](https://github.com/montlikadani/RageMode/wiki/Setup#sets-actionbar)
- [sets bossbar](https://github.com/montlikadani/RageMode/wiki/Setup#sets-bossbar)
- [create/remove/teleport hologram](https://github.com/montlikadani/RageMode/wiki/Setup#createremoveteleport-hologram)

_Some argument types_

> < text > - required argument

> [text] - optional argument

> (text) - command abbreviations

***

:warning: The game setting is in line, so follow it. For a command, it is written that it is already playable, so the command is not required.

## Adds a game
/rm addgame <gameName> <maxPlayers> - Creates a game with a given name and sets up the maximum number of players.

## Sets a lobby
/rm setlobby <gameName> - Sets the lobby spawn to the player current location.

## Sets lobby delay
/rm lobbydelay <gameName> <seconds> - Sets the delayed time of the lobby (when the time runs out, the game starts). It counts in seconds.

## Adds spawn points
/rm addspawn <gameName> - It adds spawn points to which, once the game starts, it teleports players randomly to a spawn.

***

:heavy_check_mark: _From now on, you can play them without these commands._ :arrow_down:
## Sets game time
/rm gametime <gameName> <minutes> - Sets the time of the game. It counts in minutes.

## Sets global messages
/rm globalmessages (globalmsgs) <gameName> <true|false> - This sets the player's death message. If this is not set, and if the configuration is specified, if this true, then the one who is in the game will receive the message. If both are false, they will not send a message.

## Sets actionbar
/rm actionbar <gameName> <true|false> - If this is set, the one who is in the game will receive your current rank or kill someone. It is also not necessary to configure because it exists in the configuration.

## Sets bossbar
:warning: This does not work in versions under 1.9!

/rm bossbar <gameName> <true|false> - If this is set, the player gets a bossbar message, for example, if he/she gets points or joined the game. This is also not necessary because it exists in the configuration.

### Create/remove/teleport hologram
:warning: This requires the [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays) plugin!

/rm holostats (holo) add/remove/tp - Add/remove a hologram. You can create more, as they are saved to a file so that it will not be lost after the server restarts. You can teleport the command to a given hologram.