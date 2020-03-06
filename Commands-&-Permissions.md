[ ] = optional arguments<br/>
( ) = command abbreviations<br/>
< > = required arguments

## `User commands`
Command | Description | Permission | Default
------------ | ------------- | ------------- | -------------
/ragemode (or /rm) | Help commands list. | ragemode.help.playercommands | true
/rm join <_gameName_> | Join to the specified game. | ragemode.help.playercommands or ragemode.join | true
/rm leave | Leave the current game. | ragemode.help.playercommands or ragemode.leave | true
/rm stats [player] | Shows the player statistics. | ragemode.help.playercommands or ragemode.stats | true
/rm listgames | Lists all available games. | ragemode.help.playercommands or ragemode.list | true
/rm spectate <_gameName_> | Switch to spectate mode to see what happens in that game. | ragemode.help.playercommands or ragemode.spectate | true
/rm listplayers [game] | Lists all currently playing players. | ragemode.listplayers | true
/rm admin | Shows the admin commands. | ragemode.admin.help | false

## `Admin commands`
Command | Description | Permission | Default
------------ | ------------- | ------------- | -------------
/rm reload | Reload the configuration and plugin. | ragemode.admin.reload | false
/rm convertdatabase <tpye_> | Converts the current database to the given. | ragemode.admin.convertdatabase | false
/rm resetstats [player] | Reset the specified player statistic. | ragemode.admin.stats.reset | false
/rm signupdate <gameName/all> | Updates manually the signs. | ragemode.admin.signupdate | false
/rm stop <_gameName_> | Stops the specified game. | ragemode.admin.stopgame | false
/rm kick <_gameName_> <_player_> | Kick a player from the game. | ragemode.admin.kick | false
/rm forcestart <_gameName_> | Forces the specified game to start. | ragemode.admin.forcestart | false
/rm points <set/add/take> <_player_> <_amount_> | Changes the player points. | ragemode.admin.points | false
/rm togglegame <_gameName_> | Toggles the specified game, to a player not be able to join. | ragemode.admin.togglegame | false
/rm givesaveditems <_player_> | Returns the saved inventory to the player. | ragemode.admin.givesaveditems | false

## `Setup commands`
Command | Description | Permission | Default
------------ | ------------- | ------------- | -------------
/rm addgame <_gameName_> [maxPlayers] [minPlayers] | Adds a new game. | ragemode.admin.addgame | false
/rm setlobby <_gameName_> | Sets the lobby spawn for the game. | ragemode.admin.setlobby | false
/rm addspawn <_gameName_> | Adds a new spawn location. | ragemode.admin.addspawn | false
/rm removespawn <_gameName_> <_id_> | Removes the game spawn from id. | ragemode.admin.removespawn | false
/rm removespawn <_gameName_> <_all_> | Removes all spawns in the game. | ragemode.admin.removespawn | false
/rm holostats <add/remove/tp> | Adds/remove or teleport a new hologram. | ragemode.admin.holostats | false
/rm actionbar <_gameName_> <true/false> | Actionbar on/off which display on the game. | ragemode.admin.setactionbar | false
/rm bossbar <_gameName_> <true/false> | Bossbar on/off which display on the game. | ragemode.admin.setbossbar | false
/rm gametime <_gameName_> <_minutes_> | Adding game time (in minutes) to game. | ragemode.admin.setgametime | false
/rm globalmessages <_gameName_> <true/false> | Global messages on/off which showing death or other messages. | ragemode.admin.setglobalmessages | false
/rm lobbydelay <_gameName_> < seconds> | Lobby waiting time in seconds. | ragemode.admin.setlobbydelay | false
/rm removegame <_gameName_> | Removes the specified game. | ragemode.admin.removegame | false
/rm maxplayers <_gameName_> <_maxPlayers_> | Modifies the maxplayers value for the game. | ragemode.admin.maxplayers | false
/rm minplayers <_gameName_> <_minPlayers_> | Modifies the minplayers value for the game. | ragemode.admin.minplayers | false

### Other permissions
- **ragemode.vip** - Gives access to the VIP functions.
- **ragemode.join.sign** - Gives access to join the game from sign.
- **ragemode.bypass.disabledcommands** - Allows to the player to execute the disabled commands in game.
- **ragemode.bypass.spectatorcommands** - Allows to the spectator player to execute the disabled commands in game.
