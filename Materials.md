# Overview

 Materials are one of the two main parts of the [[Material System|Material-System]]. They hold the common properties for all items made from a certain, well, material. Although there is a regular form of [Material](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/materials/Material.kt), it isn't really meant to be used for creating Material objects. Instead, you're supposed to create your own subclass or use one of the existing ones:
* [Dust Material](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/materials/DustMaterial.kt)
* [Ingot Material](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/materials/IngotMaterial.kt)
* [Gem Material](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/materials/GemMaterial.kt)
* [Fluid Materials](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/materials/FluidMaterial.kt)
* [Group Materials](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/materials/utility/GroupMaterial.kt)
* [Transition Materials](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/materials/utility/TransitionMaterial.kt)

# Builders

 Although you could create a material object, set every property and build it, PixelLib provides a [DSL Builders](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/Builders.kt) for all the default types of materials and object types. Although it could be done in Java, it's definitely recommended to use Kotlin for this.

**Java**
```java
BuildersKt.ingotMaterial("example_material", MaterialRegistry.REGULAR, 0x0F0F0F, 2, mat -> {
	mat.setComposition(Arrays.asList(new MaterialStack(MaterialRegistry.IRON), new MaterialStack(MaterialRegistry.REDSTONE, 3)));
	mat.setUnrefinedColor(0xF0F0F0);
	mat.setMeltingTemperature(4000);
	mat.setStandardBurnTime(500);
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
```

# Properties

 As previously mentioned, materials hold common properties for all items made from them. Properties can be set inside the builders and they will be taken into account when merging the material with another with the same name, or outside the builders, for overriding properties (note: when doing this, make sure it doesn't break an  important part of another mod). Although all the subclasses of Material do have some additional properties, most of them are in the regular Material class.

## Name

 The name is a property every material must have. It's the main property used to distinguish materials from each other. Materials with the same name will be merged into the same materials.

## Texture Type

 Texture Types are strings that determine the folder to get the textures for the generated item if the object type for the item doesn't have the `SINGLE_TEXTURE_TYPE` tag.

## Item Tier

 Item Tiers can be given to materials to allow mods that add tools to generate sets made from them.

## Armor Material

 Armor Materials can be given to materials to allow mods that add armor to generate sets made from them.

## Type Blacklist

 The Type Blacklist is a list of all the Object Types that items from this material won't be generated for.

### Blacklist Inversion

 The `invertBlacklist` variable lets you turn the blacklist into a whitelist, so it only generates items for the object types inside it.

## Material Tags

 Material Tags are strings that help you classify materials. They're used for filtering materials that are special in one way or another.

## Element

 Elements (chemical elements and isotopes) can be assigned to materials. This property mainly exists for tech mods, so if you aren't making a tech mod, you can just ignore it. PixelLib has all the elements on the periodic table, as well as some of the most common isotopes for you to choose from, but you can also easily add your own.

## Second Name

 Materials can be given a second name, so that they're also added to its tag. This exists for materials such as Aluminum/Aluminium, Tungstensteel/Tungsteel, etc.

## Standard Burn Time

 The Standard Burn Time represents the amount of ticks for which 144mb worth of a Dust Material or 1b worth of a Fluid Material will burn in a furnace.

## Compound Type

 The Compound Type is an enum mainly used for tech mods. It's used to determine whether a material is an alloy or compound, so that its density can be properly calculate if necessary. The default is Compound for everything but Ingot Materials.

## Harvest Tier

 The Harvest Tier of a material holds the main 3 properties for all the generated blocks made from it: 
* hardness
* resistance
* harvest level

## Extra Properties

 If you want to give existing materials a special property that isn't already in the mod, you can add it to the Extra Properties map. Using Kotlin's variable extensions, you can make them act as if they were regular properies
```kotlin
var Material.firstByproduct: Material
    get() = extraProperties["byproduct"] as? Material ?: this
    set(value) {
        extraProperties["byproduct"] = value
    }
```

## Density Multiplier

 The density multiplier is meant to be used by tech mods to change up the generated density of a material