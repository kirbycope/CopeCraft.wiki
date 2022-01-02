## Create the Map
1. Start Minecraft Java Edition
1. Select "Singleplayer"
1. Select "Create New World" and apply the following settings
   - Game Mode: Creative
   - Allow Cheats: On
1. Select "More World Options..." and apply the following settings
   - Generate Structures: OFF
   - World Type: Superflat
1. Select "Customize"
1. Select the first layer and then select "Remove Layer"
   - Repeat for all layers
1. Select "Done"
1. Select "Create New World"
1. Once the game loads, immediately press the [JUMP] key twice
1. Press the [/] key to open the command window
1. Type or Copy/Paste `tp 0 0 0` and press the [Enter] key
   - This will **t**ele**p**ort you to the coordinates x=0, y=0, and z=0
1. Press the [/] key to open the command window
1. Type or Copy/Paste `setblock 0 -1 0 minecraft:bedrock` and press the [Enter] key
   - `-64` is the lowest you can build (`0` prior to 1.18)
   - `64` is considered "Sea Level"
   - `128-130` is where clouds form
   - `319` is the height limit (`255` prior to 1.18)
1. Exit Minecraft

## Edit the Map
1. Download and install [Universal Minecraft Editor](https://www.universalminecrafteditor.com/)
1. Open UME and select "PC (Java)"
1. Select your save and then select "Open"
1. Select "World Settings" from the sidebar
1. Expand "Data" and apply the following [settings](https://minecraft.fandom.com/wiki/Java_Edition_level_format#level.dat_format)
   - allowCommands: 0
      - 1 or 0 (true/false) - true if cheats are enabled.
   - Difficulty: 2
      - 0 is Peaceful, 1 is Easy, 2 is Normal, and 3 is Hard. Defaults to 2.
   - SpawnX: 0
      - The X coordinate of the world spawn.
   - SpawnY: 0
      - The Y coordinate of the world spawn.
   - SpawnZ: 0
      - The Z coordinate of the world spawn.
   - GameType: 0
      - 0 is Survival, 1 is Creative, 2 is Adventure, 3 is Spectator.
   - Time: 0
      - The number of ticks since the start of the level.
   - WasModded: 0
      - 1 or 0 (true/false) - true if the world was opened in a modified version.
1. Select "Save" and exit

## Removing Old Player Data
1. Open the save folder
1. Delete the files
   - level.dat_old
   - session.lock
1. Delete the contents of
   - \advancements
   - \playerdata
   - \stats
