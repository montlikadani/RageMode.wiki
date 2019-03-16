## Events
- [GameJoinAttemptEvent](https://github.com/montlikadani/RageMode/wiki/API#GameJoinAttemptEvent) (cancellable)
- [GameLeaveAttemptEvent](https://github.com/montlikadani/RageMode/wiki/API#GameLeaveAttemptEvent)
- [GameStartEvent](https://github.com/montlikadani/RageMode/wiki/API#GameStartEvent)
- [GameStopEvent](https://github.com/montlikadani/RageMode/wiki/API#GameStopEvent)

### GameJoinAttemptEvent
The event is called when a player join a game.

**Example**
```java
@EventHandler
public void onGameJoin(GameJoinAttemptEvent event) {
    event.getPlayer().sendMessage("You have joined to the game " + event.getGame());
    event.setCancelled(true);
}
```

### GameLeaveAttemptEvent
The event is called when a player leave from the game.

**Example**
```java
@EventHandler
public void onGameLeave(GameLeaveAttemptEvent event) {
    event.getPlayer().sendMessage("You left the game " + event.getGame());
}
```

### GameStartEvent
The event is called when starting the game.

**Example**
```java
@EventHandler
public void onGameStart(GameStartEvent event) {
    String[] players = event.getPlayers();
    for (String playerUUID : players) {
        Player player = Bukkit.getPlayer(UUID.fromString(playerUUID));
        player.sendMessage("The game " + event.getGame() + " has started!");
    }
}
```

### GameStopEvent
The event is called when a game end.

**Example**
```java
@EventHandler
public void onGameStart(GameStartEvent event) {
    String[] players = event.getPlayers();
    for (String playerUUID : players) {
        Player player = Bukkit.getPlayer(UUID.fromString(playerUUID));
        player.sendMessage("The game " + event.getGame() + " has stopped!");
    }
}
```

