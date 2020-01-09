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
    Blocks_Whitelist: <Boolean>
    Valid_Blocks:
      - <String>
    Scatter:
      Enabled: <Boolean>
      Min_Schematics: <Integer>
      Max_Schematics: <Integer>
      Space_Between_Schematics: <Double>
      Range: <Double>
      Ground:
        Lock: <Boolean>
        Ignore_Blocks:
          - <String>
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

## Blocks_Whitelist:
Decides if the following list is a blacklist or whitelist.

## Valid_Blocks:
A list of materials that schematics can or cannot be pasted on. This is most effectively used with (Ground)[Configuration#Scatter]. See the [Complete List of Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
Examples are currently being written.

## Scatter:
Using scatter brushes allows you to paste multiple schematics at once in a radius.
* `Enabled:` Whether or not to enable scatter
* `Min_Schematics:` The *minimum* number of schematics to paste
* `Max_Schematics:` The *maximum* number of schematics to paste
* `Space_Between_Schematics:` The minimum amount of space between schematics needed to paste the schematics
* `Range:` The size of the area to find random locations to put the schematics in
* `Ground:` 
  * `Lock:` Whether or not to "lock" schematics to the ground
  * `Ignore_Blocks:` The blocks to ignore when finding ground. See the [Complete List of Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). See [Default Configuration](Default_Configuration)
  * `Bound:` The highest/lowest range to check for ground
