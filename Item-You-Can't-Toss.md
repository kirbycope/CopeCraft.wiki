![Item You Can't Toss](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/2022-01-13_17-07-50.gif)

```
# init.mcfunction #
scoreboard objectives add copecraft-menu-items dummy
scoreboard players set @s copecraft-menu-items 1
item replace entity @s hotbar.8 with minecraft:nether_star{display:{Name:'[{"text":"Menu","italic":false}]',Lore:['[{"text":"Use this item to open the menu.","italic":false}]']},HideFlags:32,MenuStar:1b} 1
```

```
## tick.mcfunction ##
execute as @a[tag=init] run execute store result score @s copecraft-menu-items run clear @s minecraft:nether_star{MenuStar:1b} 0
kill @e[type=item,nbt={Item:{tag:{MenuStar:1b}}}]
execute as @a[tag=init] run execute if entity @s[scores={copecraft-menu-items=0}] run give @s minecraft:nether_star{display:{Name:'[{"text":"Menu","italic":false}]',Lore:['[{"text":"Use this item to open the menu.","italic":false}]']},HideFlags:32,MenuStar:1b} 1
```