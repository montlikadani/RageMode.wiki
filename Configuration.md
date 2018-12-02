The latest configuration can be found on [config.yml](https://github.com/montlikadani/RageMode/blob/master/src/main/resources/config.yml) page.

# Index
### Settings
- [language](https://github.com/montlikadani/RageMode/wiki/Configuration#language)
- [statistics](https://github.com/montlikadani/RageMode/wiki/Configuration#statistics)
- [game-settings](https://github.com/montlikadani/RageMode/wiki/Configuration#game-settings)
- [death-messages](https://github.com/montlikadani/RageMode/wiki/Configuration#death-messages)
- [bossbar](https://github.com/montlikadani/RageMode/wiki/Configuration#bossbar)
- [actionbar](https://github.com/montlikadani/RageMode/wiki/Configuration#actionbar)
- [lobbydelay](https://github.com/montlikadani/RageMode/wiki/Configuration#lobbydelay)
- [gametime](https://github.com/montlikadani/RageMode/wiki/Configuration#gametime)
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
Save player stats into a YAML file. (Currently YAML supported)

**Example**
```
statistics: true
```

### Game settings
Change the global game setting. These features are when you do not specify a setting with the specified command. (Not typical for each function)

**Example**
```
game:
  global:
  ...
```

### death-messages
Death messages appear in chat. As an example, a player kills another user with a CombatAxe tool.

**Example**
```
game:
  global:
    death-messages: true
```

### bossbar
:warning: This currently is not supported!

### actionbar
Actionbar messages when the game has started.

**Example**
```
game:
  global:
    actionbar: true
```

### lobbydelay
This is when the creator does not set lobby delay with the command. (This counts in seconds!)

**Example**
```
game:
  global:
    lobbydelay: 10
```

### gametime
This is when the creator does not set game time. (It counts in minutes!)

**Example**
```
game:
  global:
    gametime: 10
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