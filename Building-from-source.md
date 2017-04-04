Download the source of the [latest release](https://github.com/gruppe-adler/TvT_UrbanOps.Altis/releases), extract it and run the included *build.sh* script. This will create .pbo files for all maps in a folder called *tmp-build* next to your source folder.

[GitHub Desktop](https://desktop.github.com/) comes with Bash emulation. Click on the little cog in the top right corner of the window to open the *Git Shell*. Navigate to the source directory and type: `bash build.sh`

## Adding your own maps
To add your own map you need to do two things: Add it to the build script and create a config for the mission.

1. Open the *build.sh* file with any editor and add the *worldName* of your map to the *islands* list.
2. Open the *cfgIslands.hpp* file with any editor and create a new class inside *cfgIslands*. Name it the same as the *worldName* of your map.

### Attributes

Attribute         | Explanation
------------------|----------------------------------------------------------------------------------------------------------------------------------------------------
displayName       | The display name of your terrain. Mostly irrelevant.
type              | Sets what type of civilians will spawn. Can be "mediterranean", "russian", "middleEastern" or "tropic"
isWoodland        | Sets if players will wear woodland or desert camo.
spawnPosBlu       | This is just a dummy position that players will be placed at on mission start before the game begins. Preferably a secluded and flat piece of land.
spawnPosOpf       | Same as spawnPosBlu. Should be a few hundred meters away though.
previewCamPos     | Position for weather preview camera during spawn selection.
previewCamTarget  | Target position for weather preview camera.
locationBlacklist | A list of all locations on the map that should not be available for the OPFOR commander.

### Example
```sqf
class Altis {
    displayName = "Altis";
    type = "mediterranean";
    isWoodland = true;
    spawnPosBlu[] = {8454.05,25140.7,0};
    spawnPosOpf[] = {8712.9,25205.4,0};
    locationBlacklist[] = {
        "AAC airfield",
        "Agios Georgios"
    };    
};
```
