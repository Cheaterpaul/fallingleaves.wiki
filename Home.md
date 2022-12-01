Welcome to the Falling Leaves wiki for Minecraft Forge!
============

# Configuration
There are a few configuration values that you can modify:

`leafSize`: modifies the size of the leaves

`leafLifespan`: modifies how long it takes for the leaves to disappear

`leafSpawnRate`: modifies the amount of leaves that are spawning

`coniferLeafSpawnRate`: modifier the amount of leaves are spawning from conifer trees (see [Datapacks](https://github.com/Cheaterpaul/fallingleaves/wiki#datapacks) for more info)

`dropFromPlayerPlacedBlocks`: weather player placed blocks should drop leaves too

`minimumFreeSpaceBelow`: how much room below the leaves block is needed for the leaves to spawn

`disableWind`: disable wind effects for the leaf particle

`windlessDimension`: a list of all dimension types where there should be no wind

`seasonFallRate`: a list of serene season fallrate modifier

# Resourcepacks
## for 1.x.x
Since the mod cannot figure out which leaves blocks are conifer leaves by itself we rely on datapacks to tell the mod this. Additionally you can modify the leaf spawnrate for each leaves block in comparison to other blocks.

To define these values you must create a json file with the block id as name in a `fallingleaves` folder under the respective modid folder.

eg. `data/minecraft/fallingleaves/spruce_leaves.json`
with the following content `{
  "spawnrate": 1.0,
  "isConifer": true
}` 
where `1.0` is the default value for the spawnrate and `false` the default whether the block is a conifer leaves block or not.

Take a look at the [included values](https://github.com/Cheaterpaul/fallingleaves/tree/1.16/src/generated/resources/data) in the mod for reference.

## for 2.x.x
### Changing leaf settings

For every leaf block you can configure spawn rate, leaf type and if it is a conifer block.
This is done by modifying/creating the file `assets/<modid>/fallingleaves/settings/<blockid>.json` with the following content:

```json
{
  "spawnrate": <double>,
  "leaf_type": <leaftype>,
  "consider_as_conifer": <boolean>
}
```

The leaf type supports the default values `fallingleaves:default` and `fallingleaves:conifer` or add a [new one](#create-leaf-types).  
the conifer setting is only relevant if no leaf type is set or for different spawn rates for normal and conifer leaves.

If no leaf type is set, the mod checks if there is a custom leaf type with the same name as the block id. If not either `fallingleaves:default` or `fallingleaves:conifer` is used depending on the `consider_as_conifer` value

### Changing textures
All textures in the `assets/fallingleaves/textures/particle` folder can simply be overwritten by a resource pack.

### Create leaf types
Leaf types define the textures that can be used for the leaves. By default, there are two leaf types: `fallingleaves:default` and `fallingleaves:conifer`.

You can create a file `assets/<modid>/fallingleaves/leaftypes/<type>.json` with the following content:

```json
{
  "textures": [
    "<modid>:<particle texture>",
    "<modid>:<particle texture>",
    "<modid>:<particle texture>",
    "<modid>:<particle texture>"
  ]
}
```

The value `fallingleaves:falling_leaf_1` will map to the texture `assets/fallingleaves/textures/particle/falling_leaf_1.png`.

Creating the type `assets/byg/fallingleaves/leaftypes/pink_cherry_leaves.json` will be automatically used for the block `byg:pink_cherry_leaves` without the need to create a settings file.





If you have suggestions for more prebuild integrations let me know.
