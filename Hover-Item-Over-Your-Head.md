![Emerald Hovering Over Head](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/teleport-emerald.gif)

```
# tick.mcfunction #
execute unless entity @e[type=item,name="Emerald"] run execute at @a run summon item ~ ~2.2 ~ {Item:{id:"minecraft:emerald",Count:1},NoGravity:1b,PickupDelay:32767}
execute at @a run tp @e[type=item,name="Emerald"] ~ ~2 ~
```

**Description** <br>
1. Each "tick" an Emerald is summoned two blocks up from the player's feet if one doesn't exist. This item has a delayed pickup (not lootable) and no gravity (still has a hover animation but doesn't fall to the ground).
1. Once we know there is an item, we summon it to above the player's position.
