## Schematic Brushes Wiki
* [Getting Started](https://github.com/CJCrafter/SchematicBrushes/wiki#getting-started)
* [Configuration](https://github.com/CJCrafter/SchematicBrushes/wiki#configuration)
* [Commands](https://github.com/CJCrafter/SchematicBrushes/wiki#commands)
* [Permissions](https://github.com/CJCrafter/SchematicBrushes/wiki#permissions)

---

## Getting Started
This plugin REQUIRES [WorldEdit](https://dev.bukkit.org/projects/worldedit). This plugin should benifit from [FAWE](https://www.spigotmc.org/resources/fast-async-worldedit-voxelsniper.13932/).  
During configuration, you will see things in `<>`. 
* `Double`: A number with a decimal
  * 0.0
  * -4.7893
  * 309.201765
* `Integer`: A number without a decimal
  * 0
  * -7
  * 1840
* `String`: A word surrounded in `""`
  * "MySchematic101"
  * "MyNameIsCJCrafter"
  * "Strings can have spaces, too"
* `Boolean`: A `true` or `false` question.
  * true
  * false

---

## Configuration
```yaml
Brushes:
  Example_Brush:
    Material: <String>
    Ignore_Air: <Boolean>
    X: <Integer>
    Y: <Integer>
    Z: <Integer>
    Rotate_X: <Integer>
    Rotate_Y: <Integer>
    Rotate_Z: <Integer>
    Schematics:
      - <String>
    Scatter:
      Enabled: <Boolean>
      Min_Schematics: <Integer>
      Max_Schematics: <Integer>
      Space_Between_Schematics: <Double>
      Range: <Double>
      Ground:
        Lock: <Boolean>
        Ignore_Transparent_Blocks: <Boolean>
        Bound: <Integer>
```
## Material: <String>
The material of the brush. Materials should be all uppercase. See the [Complete List of Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). The brushes material has no impact on the effectiveness of the brush, but I recommend keeping it as `"STICK"`

## Ignore_Air: <Boolean>
Whether or not to paste any air blocks the schematics contain. This is similar to using `//paste -a`.

## X: <Integer>
The x offset to paste the schematic. Negative values may be input.  

## Y: <Integer>
The y offset to paste the schematic. Negative values may be input.  

## Z: <Integer>
The z offset to paste the schematic. Negative values may be input.  

## Rotate_X: <Integer>
The amount to rotate a given schematic about the x axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  

## Rotate_X: <Integer>
The amount to rotate a given schematic about the x axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  

## Rotate_Z: <Integer>
The amount to rotate a given schematic about the z axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  

## Schematics: [<String>]
The schematics to paste. Schematics should be located in your `Server > plugins > WorldEdit > schematics` folder. The names you put into the list should **not** end in `.schem`. This plugin adds it automatically for you.
If multiple schematics are input, a random schematic from the list is chosen.  
Any schematics that are not loaded correctly will warn you in console.  
Examples:
* `"OAK_TREE"`
* `"My_house"`
* `"example_schematic"`

---

## Commands
The main command is `/schematicbrushes`, or `/sb`.
* `/schematicbrushes reload`: Restarts the plugin by disabling then re-enabling it.
* `/schematicbrushes get <Brush>`: Gets the given brush. Brush should be whatever you named your brush in configuration
* `/schematicbrushes give <Player> <Brush>`: Gives the given brush to a given player
* `/schematicbrushes list`: Lists all loaded brushes
* `//undo`: Undo recent brush places

## Permissions
* `schematicbrushes.use`: Permission to use the brushes
* `schematicbrushes.admin`: `Permission to use the commands`