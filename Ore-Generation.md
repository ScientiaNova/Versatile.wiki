# Overview

 PixelLib adds functions for easily adding blocks to ore generation with varying levels of configurability, such that if 2 mods add the same block to world generation, only one will actually be added. This includes:
* Adding an ore to every biome
```kotlin
OreGen.addToOreGen(Blocks.DIAMOND_BLOCK, OreFeatureConfig.FillerBlockType.NATURAL_STONE, 30, Placement.COUNT_RANGE, CountRangeConfig(5, 30, 50, 20))
```
* Adding an ore to every biome in a dimension
```kotlin
OreGen.addToOreGen(Blocks.DIAMOND_BLOCK, OreFeatureConfig.FillerBlockType.NETHERRACK, 30, Placement.COUNT_RANGE, CountRangeConfig(5, 30, 50, 20), DimensionType.THE_NETHER)
```
* Adding an ore to every biome that fulfills a requirement
```kotlin
OreGen.addToOreGen(Blocks.DIAMOND_BLOCK, Biome::isHighHumidity, OreFeatureConfig.FillerBlockType.NATURAL_STONE, 30, Placement.COUNT_RANGE, CountRangeConfig(5, 30, 50, 20))
```
* Adding an ore to every biome in a dimension that fulfills a requirement
```kotlin
OreGen.addToOreGen(Blocks.DIAMOND_BLOCK, Biome::isHighHumidity, OreFeatureConfig.FillerBlockType.NATURAL_STONE, 30, Placement.COUNT_RANGE, CountRangeConfig(5, 30, 50, 20), DimensionType.OVERWORLD)
```