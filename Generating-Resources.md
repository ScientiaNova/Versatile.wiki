# Overview

 To allow compatibility between the mods based on PixelLib, it allows you to generate resources, e.i. JSONs for the client and server side. Going by the initial example for compatibility, this allows you to have crafting recipes generated for the Copper Rods that get created when one mod adds Copper and another adds Rods. However, keep in mind this system is only meant to be used for this type of cross-mod compatibility. If you want to generate recipes for items in your mod that don't make use of the material system, you should use Minecraft/Forge's resource generation system, mainly due to the added efficiency of not having to create a recipe, convert it into a JSON and then back into a recipe.
**Note: The examples used on this page are not the intended use for the corresponding functions. They are just very simple examples**

# Adding recipes

 PixelLib provides functions for dynamically generating recipes. This includes:
* Shapeless Crafting Recipes
```kotlin
RecipeMaker.addShapelessRecipe("test_mod:easy_diamonds", ItemStack(Items.DIAMOND), Items.COAL, Items.DIRT)
```
* Shaped Crafting Recipes
```kotlin
RecipeMaker.addShapedRecipe("test_mod:shaped_diamonds", ItemStack(Items.DIAMOND, 2), " C ", "CDC", " C ", 'C', ItemTags.COALS, 'D', Blocks.DIRT)
```
* Furnace Smelting Recipes
```kotlin
RecipeMaker.addFurnaceRecipe("test_mod:gold_cooking/furnace", Tags.Items.STORAGE_BLOCKS_GOLD, Items.DIAMOND_BLOCK, 180, 0.5f)
```
* Blasting Recipes
```kotlin
RecipeMaker.addBlastingRecipe("test_mod:gold_cooking/blast_furnace", Tags.Items.STORAGE_BLOCKS_GOLD, Items.DIAMOND_BLOCK, 90, 0.05f)
```
* Smoking Recipes
```kotlin
RecipeMaker.addSmokerRecipe("test_mod:gold_cooking/smoker", Tags.Items.STORAGE_BLOCKS_GOLD, Items.DIAMOND_BLOCK, 40, 0.2f)
```
* Campfire Cooking Recipes
```kotlin
RecipeMaker.addCampfireRecipe("test_mod:gold_cooking/campfire", Tags.Items.STORAGE_BLOCKS_GOLD, Items.DIAMOND_BLOCK, 400)
```

# Adding Tags

 PixelLib also adds functions for adding items, blocks and fluids to tags (keep in mind all material items are already added to the corresponding tags). As an example:
```kotlin
TagMaps.addItemToTag("test_mod:buckets", Items.BUCKET)
TagMaps.addBlockToTag("test_mod:netherrack", Blocks.NETHERRACK)
TagMaps.addFluidToTag("test_mod:regular_water", Fluids.WATER)
```

# Adding Custom JSONs

 PixelLib also lets you inject your own custom JSON files into the client or server-side resource pack. If you're using Kotlin, the [[JSON DSL|DSLs]] makes this even easier.
```kotlin
JSONAdder.addDataJSON("test_mod:test/test.json") {
    "side" to "client"
    "number" to 1
    "onClient" to true
}
    
JSONAdder.addDataJSON("test_mod:test/test.json") {
    "side" to "server"
    "number" to 2
    "onClient" to false
}
```