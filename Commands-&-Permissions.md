[ ] = optional arguments<br/>
( ) = command abbreviations<br/>
< > = required arguments

## `User commands`
Command | Description | Permission
------------ | ------------- | -------------
/ragemode (or /rm) | Help commands list. | ragemode.help.playercommands
/rm join <_gameName_> | Join to the specified game. | ragemode.help.playercommands or ragemode.join
/rm leave | Leave the current game. | ragemode.help.playercommands or ragemode.leave
/rm stats [player] | Shows the player statistics. | ragemode.help.playercommands or ragemode.stats
/rm listgames | Lists all available games. | ragemode.help.playercommands or ragemode.list
/rm spectate <_gameName_> | Switch to spectate mode to see what happens in that game. | ragemode.help.playercommands or ragemode.spectate
/rm listplayers [game] | Lists all currently playing players. | ragemode.listplayers
/rm admin | Shows the admin commands. | ragemode.admin.help

## `Admin commands`
Command | Description | Permission
------------ | ------------- | -------------
/rm reload | Reload the configuration and plugin. | ragemode.admin.reload
/rm convertdatabase <_type_> | Converts the current database to the given. | ragemode.admin.convertdatabase
/rm resetstats [player] | Reset the specified player statistic. | ragemode.admin.stats.reset
/rm signupdate <gameName/all> | Updates manually the signs. | ragemode.admin.signupdate
/rm stop <_gameName_> | Stops the specified game. | ragemode.admin.stopgame
/rm kick <_gameName_> <_player_> | Kick a player from the game. | ragemode.admin.kick
/rm forcestart <_gameName_> | Forces the specified game to start. | ragemode.admin.forcestart
/rm points <set/add/take> <_player_> <_amount_> | Changes the player points. | ragemode.admin.points
/rm togglegame <_gameName_> | Toggles the specified game, to a player not be able to join. | ragemode.admin.togglegame 
/rm givesaveditems <_player_> | Returns the saved inventory to the player. | ragemode.admin.givesaveditems

## `Setup commands`
Command | Description | Permission
------------ | ------------- | -------------
/rm addgame <_gameName_> [maxPlayers] [minPlayers] | Adds a new game. | ragemode.admin.addgame
/rm setlobby <_gameName_> | Sets the lobby spawn for the game. | ragemode.admin.setlobby
/rm addspawn <_gameName_> | Adds a new spawn location. | ragemode.admin.addspawn
/rm addzombiespawn <_gameName_> | Adds a new zombie spawn location. | ragemode.admin.addzombiespawn
/rm removespawn <_gameName_> <_id_> | Removes the game spawn by id. | ragemode.admin.removespawn
/rm removezombiespawn <_gameName_> <_id_> | Removes the game zombie spawn by id. | ragemode.admin.removezombiespawn
/rm removespawn <_gameName_> <_all_> | Removes all spawns in the game. | ragemode.admin.removespawn
/rm setgametype <_gameName_> <_gameType_> | Sets the game type. | ragemode.admin.setgametype
/rm holostats <add/remove/tp> | Adds/remove or teleport a new hologram. | ragemode.admin.holostats
/rm actionbar <_gameName_> <true/false> | Actionbar on/off which display on the game. | ragemode.admin.setactionbar
/rm bossbar <_gameName_> <true/false> | Bossbar on/off which display on the game. | ragemode.admin.setbossbar
/rm gametime <_gameName_> <_minutes_> | Adding game time (in minutes) to game. | ragemode.admin.setgametime
/rm globalmessages <_gameName_> <true/false> | Global messages on/off which showing death or other messages. | ragemode.admin.setglobalmessages
/rm lobbydelay <_gameName_> < seconds> | Lobby waiting time in seconds. | ragemode.admin.setlobbydelay
/rm removegame <_gameName_> | Removes the specified game. | ragemode.admin.removegame
/rm maxplayers <_gameName_> <_maxPlayers_> | Modifies the maxplayers value for the game. | ragemode.admin.maxplayers
/rm minplayers <_gameName_> <_minPlayers_> | Modifies the minplayers value for the game. | ragemode.admin.minplayers

### Other permissions
- **ragemode.vip** - Gives access to the VIP functions.
- **ragemode.join.sign** - Gives access to join the game from sign.
- **ragemode.bypass.disabledcommands** - Allows to the player to execute the disabled commands in game.
- **ragemode.bypass.spectatorcommands** - Allows to the spectator player to execute the disabled commands in game.
