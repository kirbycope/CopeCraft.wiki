![Invisible Minecart](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/2022-01-12_18-58-33.gif)
## Credits
The Data and Resource Pack are the works of [@bluecommands](https://twitter.com/bluecommands). Join their discord, https://discord.com/invite/g6zHaNC.

## How to Add to Your Datapack
1. Download the [Datapack](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/invisible_minecart_datapack.zip)
1. Move the .zip file into `{yourDatapack}\datapacks`
1. Download the [Resource Pack](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/Invisible%20Minecart%20Resource%20Pack.zip)
1. Move the .zip file into `{gameDirectory}\resourcepacks`
   * Due to https://bugs.mojang.com/browse/MC-73716 you will need to load the resource pack manually
   * Otherwise, you can rename the zip file to "resources.zip" and place the root of your save/world
1. To summon an invisible Chest Minecart run
   ```
   summon minecraft:chest_minecart ~ ~1 ~ {Silent:1b,Tags:["invisible_minecart"],CustomDisplayTile:1b,CustomName:'{"text":"Menu"}',DisplayState:{Name:"minecraft:air"}}
   ```
**Note:** The tag "invisible_minecart" just tells the data pack not to process this minecart. By default, all minecarts will be invisible when the resource pack is active.

## How It Works

### data\menu\functions\main.mcfunction
```
execute as @e[type=#menu:minecarts,tag=!invisible_minecart] run function menu:invisible_minecarts
```
Each "tick" all minecarts (defined in `data\menu\tags\entity_types\minecarts.json`) that **do not** have the tag "invisible_minecart" will run the invisible_minecarts function.

### data\menu\functions\invisible_minecarts.mcfunction
```
data merge entity @s[type=minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"down"}},DisplayOffset:4}
data merge entity @s[type=chest_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"up"}},DisplayOffset:4}
data merge entity @s[type=furnace_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"north"}},DisplayOffset:4}
data merge entity @s[type=tnt_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"south"}},DisplayOffset:4}
data merge entity @s[type=hopper_minecart] {CustomDisplayTile:1,DisplayState:{Name:"minecraft:command_block",Properties:{conditional:"true",facing:"west"}},DisplayOffset:4}
tag @s add invisible_minecart
```
Object tags are set based on the minecart's type. Each minecart is given a command block to "hold". Each type of minecart gets the command block facing a certain direction. Then we give it the tag "invisible_minceart" so that `data\menu\functions\main.mcfunction` doesn't pick up processed minecarts.

### assets\minecraft\blockstates\command_block.json
```
{
    "variants": {
        "conditional=false,facing=down":  { "model": "block/command_block", "x": 90 },
        "conditional=false,facing=up":    { "model": "block/command_block", "x": 270 },
        "conditional=false,facing=north": { "model": "block/command_block" },
        "conditional=false,facing=south": { "model": "block/command_block", "y": 180 },
        "conditional=false,facing=west":  { "model": "block/command_block", "y": 270 },
        "conditional=false,facing=east":  { "model": "block/command_block"},
        "conditional=true,facing=down":  { "model": "blue/minecart/empty" },
        "conditional=true,facing=up":    { "model": "blue/minecart/chest" },
        "conditional=true,facing=north": { "model": "blue/minecart/furnace" },
        "conditional=true,facing=south": { "model": "blue/minecart/tnt" },
        "conditional=true,facing=west":  { "model": "blue/minecart/hopper" },
        "conditional=true,facing=east":  { "model": "block/command_block_conditional", "y": 90 }
    }
}
```
Using a resource pack you can apply a different model based on a block's state. If a minecart does not match any of the conditions, it will remain invisible.

### assets\minecraft\models\blue\minecart\chest.json
```
{
    "credit": "Made with Blockbench",
    "textures": {
        "0": "blue/minecart_texture",
        "1": "entity/chest/normal"
    },
    "elements": [
        {
	    "name": "Cube",
	    "from": [1, 14, 1],
	    "to": [15, 18, 15],
	    "faces": {
		"north": {"uv": [10.5, 3.75, 14, 4.75], "rotation": 180, "texture": "#1"},
		"east": {"uv": [7, 3.75, 10.5, 4.75], "rotation": 180, "texture": "#1"},
		"south": {"uv": [7, 3.75, 10.5, 4.75], "rotation": 180, "texture": "#1"},
		"west": {"uv": [7, 3.75, 10.5, 4.75], "rotation": 180, "texture": "#1"},
		"up": {"uv": [7, 0, 10.5, 3.5], "texture": "#1"}
	    }
        },
        ...
    ]
}
```
The textures and elements of the model are defined, based on the objects "facing".
