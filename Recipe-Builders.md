# Overview
 Recipes Builders let you easily add recipes to the corresponding recipe list. Although you can create your own instance, they're most easily called from [[Recipe Lists]] through `.build{ }` (for a DSL builder) and `.recipeBuilder()` (for a chained builder). They can work as both: 
 - Chained Java Builders
 - Kotlin DSL Builders

## Chained Builder
 Recipe Builders have a lot of methods allowing you to set item and fluid inputs with and without consume chances, and item and fluid inputs with and without weights.
```java
MIXER.recipeBuilder()
		.input(new ItemStack(Items.COAL, 4))
		.potentiallyConsumable(new ItemStack(Items.GLASS), 0.5f)
		.fluidInput(new FluidStack(Fluids.WATER, 1000))
		.weightedOutput(new Pair(9, new ItemStack(Items.DIAMOND)), new Pair(1, new ItemStack(Items.DIAMOND_BLOCK)))
		.time(400)
		.buildAndRegister();
```

## DSL Builder
 Recipe Builders let you directly add items and fluids to the input and output list. Although the lists themselves contain generic IRecipeStacks, there are extension functions to easily make them from Items, Fluids, Tags and the corresponding regular stacks.
```kotlin
MIXER.build {
    inputs += Items.COAL.toRStack(4)
    inputs += Items.GLASS.toRStack() to 0.5f
    fluidInputs += Fluids.WATER.toRStack()
    outputs += weightedMapOf(9 to Items.DIAMOND.toRStack(), 1 to Items.DIAMOND_BLOCK.toRStack())
    time = 400
}
```