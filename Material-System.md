# Overview

 One of the main features of PixelLib is its powerful, but simple-to-use material system. It's made up of 2 main components:
* [[Materials]]
* [[Object Types|Object-Types]]

## Compatibility
 
 One of the main benefits of this system is compatibility. For example, if one mod adds Copper and another adds Rods, PixelLib will add Copper Rods if those 2 mods are present. Moreover, if two or more materials add a Material or Object Type with the same name, they will merged into one.

# About Properties

 Both materials and object types hold properties relating to the things that are generated based on them. Properties can be set either when building the material or object type instance and those properties will be taken into account when/if the material or object types gets merged with another that has the same name, or afterwards for overriding properties of materials and object types that are already built and merged (note: when doing this, make sure it doesn't break an important part of another mod).

## Builders

 Although you could just create an instance, set all the properties one after another and build it, to make things look a bit nicer PixelLib adds DSL builders for all the default types of materials and object types. Although it's doable in Java, it's really recommended to use Kotlin for this.

**Java**
```java
BuildersKt.ingotMaterial("example_material", MaterialRegistry.REGULAR, 0x0F0F0F, 2, mat -> {
	mat.setComposition(Arrays.asList(new MaterialStack(MaterialRegistry.IRON), new MaterialStack(MaterialRegistry.REDSTONE, 3)));
	mat.setUnrefinedColor(0xF0F0F0);
	mat.setMeltingTemperature(4000);
	mat.setStandardBurnTime(500);
	return Unit.INSTANCE;
});

BuildersKt.itemType("plate", mat -> mat instanceof IngotMaterial, type -> {
	type.setBucketVolume(144);				
	type.setColor(mat -> mat.getColor() | 0x010101);
	return Unit.INSTANCE;
});
```
**Kotlin**
```kotlin
ingotMaterial("example_material", MaterialRegistry.REGULAR, 0x0F0F0F, 2) {
    composition = listOf(MaterialStack(MaterialRegistry.IRON), MaterialStack(MaterialRegistry.REDSTONE, 3))
    unrefinedColor = 0xF0F0F0
    meltingTemperature = 4000
    standardBurnTime = 500
}

itemType("plate", { it is IngotMaterial }) {
    bucketVolume = 144
    color = { it.color or 0x010101 }
}
```

# Registration

 For registering materials and object types you need to put them in a class or Kotlin object that's annotated with `@MaterialRegistryClass`. Additionally, you can add a priority in the same way you'd set it on event listeners, letting you control overrides of your materials and object types. Another benefit of this system is that it lets mods add compatibility for PixelLib without needing to reference it in other parts of the code. Also, keep in mind PixelLib's [registry](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/addition/MaterialRegistry.kt) has a LOW priority.