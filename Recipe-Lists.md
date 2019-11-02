# Overview
 Recipe Lists, as the name suggests, are list of machine recipes of a certain type. Recipe Lists types are interconnected to a type of recipe and the corresponding type of recipe builder and every recipe list has a name and a maximum number of item and fluid inputs and outputs. They let you easily find, remove, add and build new recipes through [[Recipe Builders]].

## Finding Recipes
 Recipe Lists let you easily find recipes from machine inputs, by having a map matching the name of every recipe input to a list of the recipes it's in. However, if you add custom IRecipeStacks, you're going to need to add functions to AbstractRecipeList's static `itemKeys` and `fluidKeys` map for getting all the possible input names from items and fluids correspondingly.