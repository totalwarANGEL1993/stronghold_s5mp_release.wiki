**The following description is only valid for version 0.7.0 or greater!**

# Materials

The basic files are found in the directory `extra2/shr/maps/user/stronghold_s5mp/mapping`.

Those essentials consist of the following files:

- The archive `sh_editor.bba` must be used in "Editor additional arch" to edit Stronghold maps.
- The script `callbacks.lua` must be copied in each map. This can be achived by saving a map as folder or using the BBA Tool.
- The script "mapconfig.lua" is the default map config. A copy of this file with the same name as the map file must be placed in `extra2/shr/maps/user/shs5mp_configs`.
- The script `mapscript.lua` must replace the original script of the map.

After placing all files where they belong a map should be playable.

# Map Config

## Callbacks

```lua
OnMapStart = function()
    UseWeatherSet("EuropeanWeatherSet");
end
```
This function is called when the map has been loaded.

```lua
OnGameStart = function()
end
```
This function is called after the rules have been confirmed.

```lua
OnPeaceTimeOver = function()
end
```
This function is called after the peacetime has elapsed.

```lua
OnSaveLoaded = function()
end
```
This function is called after a save has been loaded. This is only relevant for singleplayer.

## Options

```lua
Version = 1
```
Sets the version of the map. Integer are required.

```lua
DisableDefaultWinCondition = false
```
Allows to disable the default defeat condition. This conditions are dependend on the mode selection.

```lua
DisableRuleConfiguration = false
```
Allows to disable the rule configuration. This is recommended for singleplayer maps.

```lua
PeaceTime = nil
```
Allows to define a fixed peacetime. This is only recommended if the host is unable to change the settings. **In singleplayer this must be set to 0 to overwrite the default peacetime!**

```lua
PeaceTimeOpenGates = true
```
This option will open all regular walls or palisades - those which can not be placed by the player - after peacetime ends. Gates must be named like `PTGate1`, `PTGate2` and so on.

```lua
StartingSerfs = 6
```
Allows to change the amount of serfs spawned for the player.

```lua
MapStartFillClay = 2000
MapStartFillStone = 2000
MapStartFillIron = 2000
MapStartFillSulfur = 2000
MapStartFillWood = 20000
```
This option controls the amount of resources in heaps and wood piles.

```lua
Rank = {
    Initial = 0,
    Final = 7,
}
```
Sets the initial values for the starting rank and the final rank. Only values between 0 and 7 can be used for each and the final rank must be equal or greater than the initial rank.

```lua
AllowedHeroes = {
    [Entities.PU_Hero1c] = true,
    ...
}
```
Allows to sets which heroes are allowed to be picked. Each hero must be listed.