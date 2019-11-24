# Overview

 One of the main features of PixelLib is its powerful, but simple-to-use material system. It's made up of 2 main components:
* [[Materials]]
* [[Object Types|Object-Types]]

## Compatibility
 
 One of the main benefits of this system is compatibility. For example, if one mod adds Copper and another adds Rods, PixelLib will add Copper Rods if those 2 mods are present. Moreover, if two or more materials add a Material or Object Type with the same name, they will merged into one.

# Builders

 Although you could just create an instance, set all the properties one after another and register it, to make things look a bit nicer PixelLib adds Java chained and Kotlin DSL builders for easily making materials and object types.

**Java**
```java
public static final Material TEST = new IngotMaterialBuilder("example_material")
	.tier(2)
	.color(0x0F0F0F)
	.composition(Arrays.asList(new MaterialStack(BaseMaterials.IRON), new MaterialStack(BaseMaterials.REDSTONE, 3)))
	.unrefinedColor(0xF0F0F0)
	.fluidTemperature(4000)
	.standardBurnTime(500)
	.buildAndRegister();

public static final ObjectType PLATE = new ItemTypeBuilder("plate", Material::isIngotMaterial)
	.bucketVolume(144)
	.colorFunc(mat -> mat.getColor() | 0x010101)
	.buildAndRegister();
```
**Kotlin**
```kotlin
val TEST = ingotMaterial("example_material") {
    tier = 2
    color = 0x0F0F0F
    composition = listOf(BaseMaterials.IRON.toStack(), BaseMaterials.REDSTONE * 3)
    unrefinedColor = 0xF0F0F0
    fluidTemperature = 4000
    standardBurnTime = 500
}

val PLATE = itemType("plate", Material::isIngotMaterial) {
    bucketVolume = 144
    color = { it.color or 0x010101 }
}
```

# Registration

 For registering materials and object types you need to put them in a class or Kotlin object that's annotated with `@MaterialRegistry`. Additionally, you can add a priority in the same way you'd set it on event listeners, letting you control overrides of your materials and object types. Another benefit of this system is that it lets mods add compatibility for PixelLib without needing to reference it in other parts of the code. Also, keep in mind PixelLib's [registry](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/addition/BaseMaterials.kt) has a LOW priority.