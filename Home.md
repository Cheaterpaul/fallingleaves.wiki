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

# Datapacks
Since the mod cannot figure out which leaves blocks are conifer leaves by itself we rely on datapacks to tell the mod this. Additionally you can modify the leaf spawnrate for each leaves block in comparison to other blocks.

To define these values you must create a json file with the block id as name in a `fallingleaves` folder under the respective modid folder.

eg. `data/minecraft/fallingleaves/spruce_leaves.json`
with the following content `{
  "spawnrate": 1.0,
  "isConifer": true
}` 
where `1.0` is the default value for the spawnrate and `false` the default whether the block is a conifer leaves block or not.

Take a look at the [included values](https://github.com/Cheaterpaul/fallingleaves/tree/1.16/src/generated/resources/data) in the mod for reference.



If you have suggestions for more prebuild integrations let me know.
