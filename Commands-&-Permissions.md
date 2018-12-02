[ ] = optional arguments

( ) = command abbreviations

< > = required arguments

## `User commands`
Command | Description | Permission | Default
------------ | ------------- | ------------- | -------------
/ragemode (or /rm) | Help commands list. | ragemode.help.playercommands | true
/rm join **< gameName>** | Join to the specified game. | ragemode.help.playercommands or ragemode.join | true
/rm leave | Leave the current game. | ragemode.help.playercommands or ragemode.leave | true
/rm showstats **[player]** | Shows the player statistics. | ragemode.help.playercommands or ragemode.stats | true
/rm listgames | Lists all available games. | ragemode.help.playercommands or ragemode.list | true

## `Admin commands`
Command | Description | Permission | Default
------------ | ------------- | ------------- | -------------
/rm reload | Reload the configuration and plugin. | ragemode.admin.reload | false
/rm resetstats **[player]** | Reset the specified player statistic. | ragemode.admin.stats.reset | false

## `Setup commands`
Command | Description | Permission | Default
------------ | ------------- | ------------- | -------------
/rm addgame **< gameName> < maxPlayers>** | Adds a new game. | ragemode.admin.addgame | false
/rm setlobby **< gameName>** | Sets the lobby spawn for the game. | ragemode.admin.setlobby | false
/rm addspawn **< gameName>** | Adds a new spawn location. | ragemode.admin.addspawn | false
/rm holostats **<add/remove/tp>** | Adds/remove or teleport a new hologram. | ragemode.admin.holostats | false
/rm actionbar **< gameName> <true/false>** | Actionbar on/off which display on the game. | ragemode.admin.setactionbar | false
/rm bossbar **< gameName> <true/false>** | Bossbar on/off which display on the game. | ragemode.admin.setbossbar | false
/rm gametime **< gameName> < minutes>** | Adding game time (in minutes) to game. | ragemode.admin.setgametime | false
/rm globalmessages **< gameName> <true/false>** | Global messages on/off which showing death or other messages. | ragemode.admin.setglobalmessages | false
/rm lobbydelay **< gameName> < seconds>** | Lobby waiting time in seconds. | ragemode.admin.setlobbydelay | false
/rm stop **< gameName>** | Stops the specified game. | ragemode.admin.stopgame | false
/rm removegame **< gameName>** | Removes the specified game. | ragemode.admin.removegame | false
/rm kick **< gameName> < player>** | Kick a player from the game. | ragemode.admin.kick | false
/rm forcestart **< gameName>** | Forces the specified game to start. | ragemode.admin.forcestart | false

### Other permissions
- ragemode.commands.tabcomplete - Gives access to use tab-complete for commands.
- ragemode.vip - Gives access to the VIP functions.
