Minecraft tracks numerous statistics for players, such as item use and distance walked. The `statistic` placeholder allows you to access this information easily.

Examples of working placeholders:

- `%statistic_pickup.minecraft.lapis_block%` shows the number of lapis blocks the player has picked up.
- `%statistic_playoneminute%` shows how much time, in ticks, the player has played. (For better formatting, use `%player_time_played%`.
- `%statistic_useitem%` shows the number of items the player has used. This includes items from both vanilla Minecraft and mods.
- `%statistic_drop.minecraft%` shows the number of items the player has dropped, so long as it is from vanilla Minecraft.
- `%statistic_deaths%` counts the number of deaths the player has had.

If your statistic contains a '.' in it, and you want to have the total of all things after the '.' (for instance, all blocks broken), you can just omit everything after said '.' and PlaceholderAPI will sum the statistics for you.

Here is a list (to an extent) of what is supported:
![Part one](http://i.imgur.com/fUmvhZS.png)
![Part two](http://i.imgur.com/xTAImGw.png)

Note that, in the placeholder, you do not use `stat.` and that the placeholder is case-insensitive (so USEITEM works just as useItem and useitem do). The spoilers are available on the **[Scoreboard Minecraft Wiki page](http://minecraft.gamepedia.com/Scoreboard#Criteria)**.