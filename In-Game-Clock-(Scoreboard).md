![In-Game Clock](https://github.com/kirbycope/CopeCraft/raw/main/_documentation/in-game-clock.gif)

```
# load.mcfunction #
scoreboard objectives add copecraft-clock dummy {"text":"In-Game Clock", "color":"gold"}
scoreboard objectives setdisplay sidebar copecraft-clock
```

```
# tick.mcfunction #
execute store result score Time(24H): copecraft-clock run time query daytime
```

**Description** <br>
Each "tick" the scoreboard will update with the current "gametime".
