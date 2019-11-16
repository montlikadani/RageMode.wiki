## How can I use bonuses?

The list of bonus types found in configuration in the bonuses section.

Currently supported bonus types:
> effect

> points

### How to use these?

It's easy to use, create any line of bonus, just follow this instruction.

First, you can modify the chance of the kill bonuses, so bonuses are randomly activated.

**Example**

    chance: 60

Bonus lists are coming now!

If you want to give point reward to player when a player killed an another player, will add double bonus points to the killer.

**Example**

    list:
    - "points:15"

If you want to give potion effect reward to player when a player killed an another player, will adding effect to the killer.

**Example**

    list:
    - "effect:regeneration:20:2"

Usage of effects: `effect:<effectName>:<durationInSeconds>:<amplifier>`

Effect types found in [PotionEffectTypes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html) site