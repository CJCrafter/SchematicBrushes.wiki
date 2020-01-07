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

## Creating a schematic
1. Use `//wand` to get a wooden axe]
2. Select a region that contains your build by left clicking and right clicking corners
3. Use `//copy`
4. Use `//schematic save My_Schematic_Name_01`

Now, just copy the "My_Schematic_Name_01", and paste it into the `config.yml` file under your brush's schematics.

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