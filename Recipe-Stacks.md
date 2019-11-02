# Overview
 PixelLib's recipes use `IRecipeStack`s for item and fluid inputs and outputs instead of regular item and fluid stacks. The benefit of this is that it allows other mods to add their own implementations of Recipe Stacks for their custom recipes. Every recipe stack has a name that's mapped to the recipes it's used in, a stack count, a match method and a method for getting the list of stacks when it's used as a recipe output. PixelLib adds 4 default implementations of `IRecipeStack`:
 - Item Recipe Stack
 - Item Tag Recipe Stack
 - Fluid Recipe Stack
 - Fluid Tag Recipe Stack