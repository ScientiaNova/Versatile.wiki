# Overview

 For having some shorter code, PixelLib also adds miscellaneous utility extension functions (and values). All of them could also be used in Java as static functions. This includes:
* values for getting single colors out of an ARGB integer
```kotlin
val color = 0x11F0147F.toInt()
val vec = Vector4f(color.alphaF, color.redF, color.blueF, color.greenF)
```
* a function for rounding floats and double to a certain decimal place
```kotlin
val num = 25.495.round(2)
```
* a function for turning floats or doubles into an integer if possible
```kotlin
val num = 25.00.shorten()
```
* a value for checking if a direction is vertical or horizontal
```kotlin
val facing = if (current.isVertical) Direction.SOUTH else if (current.isHorizontal) Direction.
```
* functions for displaying whole numbers in superscipt or subscript
```kotlin
val super = 123.toSuperscript()
val sub = 321.toSubscript()
```
* a function for writing and reading fluid stacks from packet buffers
```kotlin
buff.write(FluidStack(Fluids.WATER, 2000))
val stack = buff.readFluidStack()
```
* a function for turning an item or block into an item stack and a fluid into a fluid stack
```kotlin
val iStack = Blocks.STONE.toStack()
val fStack = Fluids.LAVA.toStack()
```
* a function for easily spawning an item in the world
```kotlin
event.world.spawnIteminWorld(BlockPos(1.0, 1.0, 1.0), ItemStack(Items.DIAMOND))
```