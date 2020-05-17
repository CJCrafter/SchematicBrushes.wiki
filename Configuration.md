## Configuration
```yaml
Brushes:
  Brush_Of_Trees:
    Material: "STICK"
    Ignore_Air: true
    Copy_Biomes: false
    Copy_Entities: false
    X: 0
    Y: -1
    Z: 0
    Rotate_X: -1
    Rotate_Y: 0
    Rotate_Z: 0
    Schematics:
      - Schematic1~0.50
      - Schematic2~0.25
      - Schematic3~0.35
    Branch:
      Enabled: true
      Depth: 1
      Distance_Multiplier: 4.5
      Min_Schematics: 10
      Max_Schematics: 10
      Space_Between_Schematics: 5.53
      Range: 35.87
      Block_Whitelist: true
      Valid_Blocks:
        - GRASS_BLOCK
        - DIRT
      Ground:
        Lock: true
        Ignore_Blocks:
          - AIR
          - GRASS
          - FERN
          - CAVE_AIR
        Bound: 20
```
## Material
The item used for the brush. `STICK` is a good material for this

## Ignore_Air
`true` if you **do not** want to paste air blocks from the schematic. This is useful for things like roots under trees and basements in buildings

## Copy_Biomes
`true` if you want to copy the biomes from the schematic.

## Copy_Entities
`true` if you want to copy entities from the schematic

## X
The x offset to paste the schematic

## Y
The y offset to paste the schematic

## Z
the z offset to paste the schematic

## Rotate_X
The rotation about the X axis. Make sure to use multiples of 90 (0, 90, 180, 270, 360). If you want random rotations, just set this to -1.

## Rotate_Y
The rotation about the Y axis. Make sure to use multiples of 90 (0, 90, 180, 270, 360). If you want random rotations, just set this to -1.

## Rotate_Z
The rotation about the Z axis. Make sure to use multiples of 90 (0, 90, 180, 270, 360). If you want random rotations, just set this to -1.

## Schematics
Which schematics and chances to use. The format is `<Schematic>~<Chance>`. For example:

```yaml
    Schematics:
      - SUPER_COMMON_TREE.schematic~1.0
      - COMMON_TREE.schematic~0.75
      - RARE_TREE.schematic~0.20
      - SUPER_RARE_TREE.schematic~0.05
```
This is a bit hard to understand, but the program randomly chooses something from the list and checks the chance randomly. This means that the `SUPER_COMMON_TREE` is pasted super often because it has a `100%` chance, and the `SUPER_RARE_TREE` is not pasted often because it has a `5%` chance.

If you do not specify a chance, it defaults to `100%`.

This is useful for having some trees appear more often in your forest, or some buildings more often, etc.

## Branch
This is an advanced "seed" feature. It uses recursion to seed outwards. It's hard to explain how this works simply, so I suggest trying this out for yourself so you can learn how to use it.

* `Enabled`: true if you want to use the branch feature
* `Depth`: The number of times to branch out. I suggest using values 1-3.
* `Distance_Multiplier`: The distance between branches. I suggest using values 3.0-4.5
* `Min_Schematics`: The minimum number of schematics to paste
* `Max_Schematics`: The maximum number of schematics to paste
* `Space_Between_Schematics`: The minimum distance between schematics
* `Range`: The maximum distance the brush can branch out and paste schematics
* `Block_Whitelist`: `true` if you want the following list to be a whitelist, `false` for blacklist
* `Valid_Blocks`: A blacklist/whitelist (Depending on the above value ^) of which blocks to paste schematics on
* `Ground`:
  * `Lock`: Whether or not to lock schematics to the ground
  * `Ignore_Blocks`: Which blocks to NOT count as ground. Make sure you add `AIR` to this list!!
  * `Bound`: How high or low to check for ground blocks