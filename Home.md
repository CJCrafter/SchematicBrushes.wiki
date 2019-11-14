## Schematic Brushes
* [Getting Started](https://github.com/CJCrafter/SchematicBrushes/wiki#getting-started)
* [Configuration](https://github.com/CJCrafter/SchematicBrushes/wiki#configuration)
* [Commands](https://github.com/CJCrafter/SchematicBrushes/wiki#commands)
* [Permissions](https://github.com/CJCrafter/SchematicBrushes/wiki#permissions)

---

## Getting Started
This plugin REQUIRES [WorldEdit](https://dev.bukkit.org/projects/worldedit). This plugin should benifit from [FAWE](https://www.spigotmc.org/resources/fast-async-worldedit-voxelsniper.13932/).  
During configuration, you will see things in `<>`. 
* `Integer`: A number without a decimal. `0`
* `String`: A word surronded in `""`
* `Boolean`: `true` or `false`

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
```
## Material: <String>
The material of the brush. Materials should be all uppercase. See the [Complete List of Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)  
Examples:
* `"STICK"`
* `"BONE"`

## Ignore_Air: <Boolean>
Whether or not to paste air blocks from the schematic.  
Examples:
* `true`
* `false`

## X: <Integer>
The x offset to paste the schematic. Negative values may be input.  
Examples:
* `5`
* `-3`

## Y: <Integer>
The y offset to paste the schematic. Negative values may be input.  
Examples:
* `-1`

## Z: <Integer>
The z offset to paste the schematic. Negative values may be input.  
Examples:
* `0`

## Rotate_X: <Integer>
The amount to rotate a given schematic about the x axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  
Examples:
* `90`

## Rotate_X: <Integer>
The amount to rotate a given schematic about the x axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  
Examples:
* `270`
* `-1`

## Rotate_Z: <Integer>
The amount to rotate a given schematic about the z axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  
Examples:
* `0`
* `180`

## Schematics: [<String>]
The schematics to paste. Schematics should be located in your `Server > plugins > WorldEdit > schematics` folder. Schematics put here should NOT have the `.schem` file extension, the plugin adds the manually.  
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