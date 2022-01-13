## Credits
The Resource Pack is the work of [@bluecommands](https://twitter.com/bluecommands). Join their discord, https://discord.com/invite/g6zHaNC.

## How to Add to Your Datapack
1. Download the [Datapack](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/invisible_minecart_datapack.zip)
1. Move the .zip file into `{yourDatapack}\datapacks`
1. Download the [Resource Pack](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/Invisible%20Minecart%20Resource%20Pack.zip)
1. Move the .zip file into `{gameDirectory}\resourcepacks`
1. To use run the following command <br>
   `summon minecraft:chest_minecart ~ ~1 ~ {Silent:1b,Tags:["invisible_minecart"],CustomDisplayTile:1b,CustomName:'{"text":"Menu"}',DisplayState:{Name:"minecraft:air"}}`

## How It Works

```
## tick.mcfunction ##
execute as @e[type=#menu:minecarts,tag=!invisible_minecart] run function menu:invisible_minecarts
```
Each "tick" all minecarts (defined in `data\menu\tags\entity_types\minecarts.json`) that **do not** have the tag "invisible_minecart" will run the invisible_minecarts function (in `data\menu\functions\invisible_minecarts.mcfunction`). Note: Minecarts are [Entity](https://minecraft.fandom.com/wiki/Entity) objects.


```
## invisible_minecarts.mcfunction ##
data merge entity @s[type=minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"down"}},DisplayOffset:4}
data merge entity @s[type=chest_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"up"}},DisplayOffset:4}
data merge entity @s[type=furnace_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"north"}},DisplayOffset:4}
data merge entity @s[type=tnt_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"south"}},DisplayOffset:4}
data merge entity @s[type=hopper_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"west"}},DisplayOffset:4}
tag @s add invisible_minecart
```

Object tags are set based on the minecart's type. Each minecart is given a command block to "hold". Each type of minecart gets the command block facing a certain direction. Then we give it the tag "invisible_minceart" so that `tick.mcfunction` doesn't run for this minecart again.

