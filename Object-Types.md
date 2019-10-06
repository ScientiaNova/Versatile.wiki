# Overview

 Object Types are one of the two main parts of the [[Material System|Material-System]]. They hold the common properties for all items/blocks/fluid of a certain type, such as Ingots, Nuggets, regular Blocks, etc. The actual [Object Type](https://github.com/EmosewaPixel/PixelLib/blob/master/src/main/java/com/emosewapixel/pixellib/materialsystem/types/ObjectType.kt) class is abstract and needs to be subclassed for the type of object you want to generate. PixelLib has 3 default implementations for it:
* [[Item Types]]
* [[Block Types]]
* [[Fluid Types]]

# Properties

 Although the subclasses of Object Type do have special properties relating to what they're generating, there are a couple of properties that all of them share.

## Name

 The name is a property every Object Type must have. It's the main property used to set them apart from one another. If two or more Object Types have the same name, they will be merged into one.

## Requirement

 The requirement is the condition that materials need to met for items of this type that are made from them will be generated.

## Object Constructor

 The Object Constructor is the constructor for creating a corresponding object based on a material and this object type. All the default implementations have a default constructor.

## Bucket Volume

 The Bucket Volume is the amount of milibuckets of fluid that objects of this type would take up if melted.

## Type Tags

 Type Tags are strings that help you classify object types. They're used for filtering objects of a special object type.

## Index Blacklist

 This is the blacklist of color indices in the model of this object that won't be colored with its material's color.

## Extra Properties

 Extra Properties are a map of Strings and Objects meant for adding properties to existing materials that don't exist by default. This works really well with Kotlin's extension variables.
```kotlin
var ObjectType<*, *>.purity: Float
    get() = (extraProperties["purity"] as? Float) ?: 1f
    set(value) {
        extraProperties["purity"] = value
    }
```

## Registry Name Builder

 `buildRegistryName` is a property that holds an extension function which takes a material for building the registry name for the generated object.

## Tag Name Builder

 `buildTagName` is a property that holds an extension function which takes a material for creating the resource location of the tag entry for the generated object.

## Color Function

 `color` is a property that holds a function which takes a material that creates the color that the generated object's model gets colored with.

## Density Multiplier

 The Density Multiplier is a property meant to be used by tech mods, which affects the density of the generated object.