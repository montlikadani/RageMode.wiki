## Events
- [GameCreateEvent](https://github.com/montlikadani/RageMode/wiki/API#GameCreateEvent)
- [GameDeleteEvent](https://github.com/montlikadani/RageMode/wiki/API#GameDeleteEvent)
- [GameJoinAttemptEvent](https://github.com/montlikadani/RageMode/wiki/API#GameJoinAttemptEvent) (cancellable)
- [GameLeaveAttemptEvent](https://github.com/montlikadani/RageMode/wiki/API#GameLeaveAttemptEvent) (cancellable)
- [SpectatorJoinToGameEvent](https://github.com/montlikadani/RageMode/wiki/API#SpectatorJoinToGameEvent)
- [SpectatorLeaveFromGameEvent](https://github.com/montlikadani/RageMode/wiki/API#SpectatorLeaveFromGameEvent)
- [GameStartEvent](https://github.com/montlikadani/RageMode/wiki/API#GameStartEvent)
- [GameStopEvent](https://github.com/montlikadani/RageMode/wiki/API#GameStopEvent)
- [PlayerKickedFromGame](https://github.com/montlikadani/RageMode/wiki/API#PlayerKickedFromGame)
- [PlayerWinEvent](https://github.com/montlikadani/RageMode/wiki/API#PlayerWinEvent)
- [RMPlayerKilledEvent](https://github.com/montlikadani/RageMode/wiki/API#RMPlayerKilledEvent)

### GameCreateEvent
The event is called when creates a new game.

**Example**
```java
@EventHandler
public void onGameCreate(GameCreateEvent e) {
    // do something
}
```
### GameDeleteEvent
The event is called when deletes a game.

**Example**
```java
@EventHandler
public void onGameDelete(GameDeleteEvent ev) {
    // do something
}
```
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
### SpectatorJoinToGameEvent
The event is called when a player want to spectator in a game.

**Example**
```java
@EventHandler
public void onSpecJoin(SpectatorJoinToGameEvent event) {
    event.getPlayer().sendMessage("You have joined to " + event.getGame() + " game in spectator mode.");
}
```
### SpectatorLeaveFromGameEvent
The event is called when a spectator player leaves from a game.

**Example**
```java
@EventHandler
public void onSpecLeft(SpectatorLeaveFromGameEvent event) {
    event.getPlayer().sendMessage("You has been left from " + event.getGame() + " game.");
}
```
### GameStartEvent
The event is called when starting the game.

**Example**
```java
@EventHandler
public void onGameStart(GameStartEvent event) {
    List<String> players = event.getPlayers();
    for (String uuids : players) {
        Player player = Bukkit.getPlayer(UUID.fromString(uuids));
        player.sendMessage("The game " + event.getGame() + " has started!");
    }
}
```
### GameStopEvent
The event is called when a game end.

**Example**
```java
@EventHandler
public void onGameStop(GameStopEvent event) {
    List<String> players = event.getPlayers();
    for (String uuids : players) {
        Player player = Bukkit.getPlayer(UUID.fromString(uuids));
        player.sendMessage("The game " + event.getGame() + " has stopped!");
    }
}
```
### PlayerKickedFromGame
The event is called when kicked a player from game.

**Example**
```java
@EventHandler
public void onPlayerKickFromGame(PlayerKickedFromGame event) {
    event.getTarget().sendMessage("You were kicked from " + event.getGame() + " game! By: " + event.getBySender());
}
```
### PlayerWinEvent
The event is called when a player won a game.


**Example**
```java
@EventHandler
public void onPlayerWinGame(PlayerWinEvent event) {
    event.getPlayer().sendMessage("You have won the game " + event.getGame() + "!");
}
```
### RMPlayerKilledEvent
The event is called when a player kills an other player in game.

**Example**
```java
@EventHandler
public void onPlayerKilled(RMPlayerKilledEvent event) {
    event.getKiller().sendMessage("You were killed " + event.getPlayer() + ", with "
            + event.getTool() + " tool!");
}
```