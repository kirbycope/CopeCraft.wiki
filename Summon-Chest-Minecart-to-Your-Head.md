![Summon Chest Minecart](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/teleport-chest-minecart.gif)

```
# load.mcfunction #
item replace entity @p hotbar.8 with nether_star{display:{Name:'[{"text":"Menu","italic":false}]',Lore:['[{"text":"Use this item to open the menu.","italic":false}]']},HideFlags:1} 1
```

```
# tick.mcfunction #
execute if entity @a[nbt={SelectedItem:{id:"minecraft:nether_star",tag:{display:{Name:'[{"text":"Menu","italic":false}]'}}}}] run function copecraft:menus/chest-menu-open
execute if entity @a[nbt=!{SelectedItem:{id:"minecraft:nether_star",tag:{display:{Name:'[{"text":"Menu","italic":false}]'}}}}] run tp @e[type=minecraft:chest_minecart] 0 320 0
```

```
# copecraft\menus\chest-menu-open.mcfunction #
execute unless entity @e[nbt={CustomDisplayTile:1b,DisplayState:{Name:"minecraft:air"}}] run summon minecraft:chest_minecart -42 320 -42 {CustomName:'"Menu Chest"',CustomDisplayTile:1b,DisplayState:{Name:"minecraft:air"},Silent:1}
execute at @e[nbt={SelectedItem:{id:"minecraft:nether_star",tag:{display:{Name:'[{"text":"Menu","italic":false}]'}}}}] run tp @e[type=minecraft:chest_minecart] ~ ~1.2 ~
item replace entity @e[type=minecraft:chest_minecart] container.13 with minecraft:barrier
```

**Description** <br>
First, a `chest_minecart` (with an invisible chest) is summoned to a "safe" place.
Then, if the player is holding a `nether_star` (with the name "Menu"), then the `chest_minecart` is summoned to the player's head. Then if the player clicks while in the chest, a "Menu" can be shown by manipulating the inventory.