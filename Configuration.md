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

## X:
The x offset to paste the schematic. Negative values may be input.  

## Y: 
The y offset to paste the schematic. Negative values may be input.  

## Z:
The z offset to paste the schematic. Negative values may be input.  

## Rotate_X:
The amount to rotate a given schematic about the x axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  

## Rotate_X: 
The amount to rotate a given schematic about the x axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  

## Rotate_Z:
The amount to rotate a given schematic about the z axis. `0` will result in no rotation. `-1` will result in random rotation. All Rotations should be in multiples of `90`  

## Schematics: 
The schematics to paste. Schematics should be located in your `Server > plugins > WorldEdit > schematics` folder. You should NOT enable per player schematics. I may add support for this upon request.
If your schematics end in `.schematic` (Ex. `MyTree.schematic`, `TheHouse.schematic`), you should add `.schematic` to the end of the name. If you schematics end in `.schem` (Ex. `MyTree.schem`, `TheHouse.schem`), you don't have to add anything. (You may add `.schem` if you would like)

Examples:
* `"OAK_TREE"`
* `"My_house"`
* `"example_schematic.schematic"`

## Blocks_Whitelist:
Decides if the [following list](https://github.com/CJCrafter/SchematicBrushes/wiki/Configuration#valid_blocks) is a blacklist or whitelist.

## Valid_Blocks: 
A list of materials that schematics can or cannot be pasted on. This is most effectively used with [Scatter Ground Feature](https://github.com/CJCrafter/SchematicBrushes/wiki/Configuration#scatter). See the [Complete List of Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
```yaml
      Block_Whitelist: true
      Valid_Blocks:
        - GRASS_BLOCK
        - DIRT
```
Allows schematics to be pasted **exclusively** on grass blocks and dirt blocks.
```yaml
      Block_Whitelist: false
      Valid_Blocks:
        - BEDROCK
        - WATER
        - STONE
```
Allows schematics to be pasted on **everything except** bedrock, water, and stone. 
Only allows schematics to be pasted on grass blocks and dirt blocks.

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
