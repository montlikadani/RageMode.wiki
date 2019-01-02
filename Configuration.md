The latest configuration can be found on [config.yml](https://github.com/montlikadani/RageMode/blob/master/src/main/resources/config.yml) page.

# Index
### Settings
- [language](https://github.com/montlikadani/RageMode/wiki/Configuration#language)
- [statistics](https://github.com/montlikadani/RageMode/wiki/Configuration#statistics)
- [metrics](https://github.com/montlikadani/RageMode/wiki/Configuration#metrics)
- [mysql](https://github.com/montlikadani/RageMode/wiki/Configuration#mysql)
- [signs](https://github.com/montlikadani/RageMode/wiki/Configuration#signs)
- [titles](https://github.com/montlikadani/RageMode/wiki/Configuration#titles)
- [game-settings](https://github.com/montlikadani/RageMode/wiki/Configuration#game-settings)
- [lobby](https://github.com/montlikadani/RageMode/wiki/Configuration#lobby)
- [disable-player-achievement](https://github.com/montlikadani/RageMode/wiki/Configuration#disable-player-achievement)
- [death-messages](https://github.com/montlikadani/RageMode/wiki/Configuration#death-messages)
- [keep-inventory-on-death](https://github.com/montlikadani/RageMode/wiki/Configuration#keep-inventory-on-death)
- [bossbar](https://github.com/montlikadani/RageMode/wiki/Configuration#bossbar)
- [actionbar](https://github.com/montlikadani/RageMode/wiki/Configuration#actionbar)
- [gametime](https://github.com/montlikadani/RageMode/wiki/Configuration#gametime)
- [switch-gamemode-to-spectator-at-end-of-game](https://github.com/montlikadani/RageMode/wiki/Configuration#switch-gamemode-to-spectator-at-end-of-game)
- [chat-format](https://github.com/montlikadani/RageMode/wiki/Configuration#chat-format)
- [commands](https://github.com/montlikadani/RageMode/wiki/Configuration#commands)
- [execute commands when player left while playing in a game](https://github.com/montlikadani/RageMode/wiki/Configuration#execute-commands-when-player-left-while-playing-in-a-game)

# Descriptions
### language
The language to be set for the plugin is the language in which the messages are sent.

> **Current supported languages on [Languages](https://github.com/montlikadani/RageMode/wiki/Languages) tab.**

> **Current language files can be found on [locale](https://github.com/montlikadani/RageMode/tree/master/src/main/resources/locale) page.**

**Example**
```
language: en
```
### statistics
Save player stats into a YAML file or MySQL database.

:warning: MySQL not tested!

**Example**
```
statistics: mysql
```
### metrics
Sends statistic to bStats metrics.

**Example**
```
metrics: true
```
### mysql
MySQL database registration (name, password, host, port) to save player statistic.

**Example**
```
MySQL:
  username: youraccountname
  password: password
  database: database
  host: localhost
  port: "2004"
```
### signs
The text of the signs can be edited and displayed in the game. **Warning! The sign text (list) should contain only 4 lines, because if there is more, the console will throw a long error.**

**Example**
```
signs:
  enable: true
  game:
    running: "&6&oRunning..."
    waiting: "&cWaiting..."
  list:
  - "&3[&5RageMode&3]"
  - "&a%game%"
  - "&ePlayers&3 [%current-players%/%max-players%&3]"
  - "%running%"
```
### titles
Title texts, for example, when a player won the game or joined a game.

**Example**
```
  join-game:
    title: "&e%game%"
    subtitle: "&3by yourname
    fade-in: 20
    stay: 50
    fade-out: 20
  player-won:
    title: "&2Congratulations!"
    subtitle: "&e%winner%&6 won this round!"
    ...
  you-won:
    title: "&aCongratulations!"
    subtitle: "&2You won this round!"
    ...
```

### Game settings
Change the global game setting. These features are when you do not specify a setting with the specified command. (Not typical for each function)

**Example**
```
game:
  global:
  ...
```
### lobby
Players join here first. Some features about this.

**Example**
```
game:
  global:
    lobby:
      # Minimum players to start the lobby timer.
      # If this is less than 1, then 2 defaults.
      min-players-to-start-lobby-timer: 2
      # Lobby delay to start the game in seconds.
      delay: 30
      # Sending lobby waiting message to start game in seconds.
      time-to-send-message: 9
```
### disable-player-achievement
Disabling the player achievement event when the player in the game.

**Example**
```
game:
  global:
    disable-player-achievement-award: true
```
### death-messages
Death messages appear in chat. As an example, a player kills another user with a CombatAxe tool.

**Example**
```
game:
  global:
    death-messages: true
```
### keep-inventory-on-death
Keeps the player inventory when the player is in the game and died.

**Example**
```
game:
  global:
    keep-inventory-on-death: true
```
### bossbar
Bossbar messages that are in the game. (Only 1.9+)

**Example**
```
game:
  global:
    bossbar: true
```
### actionbar
Actionbar messages when the game has started.

**Example**
```
game:
  global:
    actionbar: true
```
### gametime
This is when the creator does not set game time. (It counts in minutes!)

**Example**
```
game:
  global:
    gametime: 10
```
### switch-gamemode-to-spectator-at-end-of-game
Switching the player game mode to spectator at end of game. (Ignores the winner player)

**Example**
```
game:
  global:
    switch-gamemode-to-spectator-at-end-of-game: true
```
### chat-format
The enables to change the chat format when a player plays in game.

**Example**
```
game:
  global:
    chat-format:
      enable: true
      format: "&e[%points%]&r %player%&7:&r %message%"
```
### commands
This is the in-game commands that the player can use when joined to a game.

**Example**
```
game:
  global:
    commands:
    - "ragemode leave"
    ...
```

### execute commands when player left while playing in a game
This will execute the console commands when the player has left the current game. (This is not valid if the player **/rm leave** command is entered)

**Example**
```
game:
  global:
    run-commands-for-player-left-while-playing:
      enable: true
      commands:
      - "tell &cWhy you left, while you play?"
      ...
```