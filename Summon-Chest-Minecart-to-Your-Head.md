![Summon Chest Minecart](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/teleport-chest-minecart.gif)

```
# init.mcfunction #
item replace entity @s hotbar.8 with minecraft:nether_star{display:{Name:'[{"text":"Menu","italic":false}]',Lore:['[{"text":"Use this item to open the menu.","italic":false}]']},HideFlags:32,MenuStar:1b} 1
```

```
# tick.mcfunction #
execute as @a[nbt={SelectedItem:{tag:{MenuStar:1b}}}] run function copecraft:menus/chest-menu-open
execute as @a[nbt=!{SelectedItem:{tag:{MenuStar:1b}}}] run tp @e[tag=menu_chest] 0 -250 0
```

```
# copecraft\menus\chest-menu-open.mcfunction #
execute if entity @e[tag=menu_chest] at @s run tp @e[tag=menu_chest] ~ ~1.2 ~
execute unless entity @e[tag=menu_chest] at @s run summon minecraft:chest_minecart ~ ~1.2 ~ {CustomDisplayTile:1b,CustomName:'{"text":"Chest Menu"}',DisplayState:{Name:"minecraft:air"},Silent:1b,Tags:["menu_chest"]}
```

**Description** <br>
If the player is holding a `nether_star` (with the tag "MenuStar"), then the `chest_minecart` is summoned to the player's head.<be>
Then if the player clicks while in the chest, a "Menu" can be shown by manipulating the inventory.<be>
If the player is not holding the MenuStar, then the chest is tossed into the void.
