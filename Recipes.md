# Overview
 Recipes are the core component of the [[Recipe System]] that everything else is based off of. Although you could create recipe objects yourself, there are [[Recipe Builders]] to make that whole process easier. PixelLib adds 2 base types of recipes that you can subclass to your needs:
 - Simple Machine Recipes
 - Energy Machine Recipes

# Simple Machine Recipes
 Simple Machine Recipes are the base type of recipe. They only have item and fluid inputs and outputs, and a processing time and could be used by machines that consume something else for processing that isn't a part of the recipe, such as fuel-based machines. However, that doesn't mean they don't have a lot of configurability.

## Inputs
 Simple Machine Recipes have item inputs which are paired with their consume chances and fluids which are paired with their consume chances. This of course means that you can have different versions of a recipe that take an unconsumable catalyst which makes it faster, duplication machines that keep their inputs, etc.

## Outputs
 Simple Machine Recipes have item and fluid outputs that represent lists of weighted maps. That means you can have recipes that have possible byproducts, recycling  machines that could give varying components of the input, etc.

# Energy Machine Recipes
 Energy Machine Recipes take everything Simple Machines Recipes do, with the addition of energy per tick. They're of course meant to be used by powered machines.