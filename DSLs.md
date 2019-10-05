# Overview

 One of the things Kotlin adds to the table is the ability to create DSLs for easily working with branching data structures. As such, PixelLib adds a DSL for the 2 main branching data structures used in modding:
* JSON
* NBT

## JSON

 JSON has a very simple format to work with when using `.json` files. However, when you want to use create JSON objects in code it isn't that simple. That's why PixelLib adds a JSON DSL that tries to mimic the syntax of `.json` files. The main differences are: 
* instead of colons you use `to`, which can be a bit problematic since it is a default infix functions, meaning it might make debugging a bit difficult
* when setting a compound you only need curly braces
* arrays aren't made in literals (until Kotlin adds that feature)
* there are no commans for separating lines

**JSON**
```json
{
  "number": 15,
  "subObject": {
    "string": "This is a String",
    "true": false,
    "itemStack": {
      "item": "minecraft:coal",
      "count": 2
    },
    "array": [1, 2, "three"]
  },
  "end": 1
}
```

**Kotlin**
```kotlin
json {
    "number" to 15
    "subObject" {
        "string" to "This is a String"
        "true" to false
        "itemStack" to ItemStack(Items.COAL, 2)
        "array" to arrayOf<JsonElement>(1.toJson(), 2.toJson(), "three".toJson())
    }
    "end" to 1
}
```

## NBT

 When it comes to working with code, NBT has the exact same problem as JSON. Due to all their similarities, the NBT DSL has the exact same syntax as the JSON DSL The only difference is that you can't use mixed arrays.
```kotlin
nbt {
    "integer" to 5
    "subObject" {
        "string" to "This is a String"
        "true" to false
        "extra" {
            "double" to 21.420
            "itemStack" to ItemStack(Items.COAL, 2)
        }
        "array" to intArrayOf(1, 2, 3)
    }
    "end" to 1
}
```

## Commands

 Aside from the 2 main DSLs, PixelLib also adds a couple of functions to make the Command builder a bit more of a DSL builder. As an example you can check out the [debug commands](https://github.com/EmosewaPixel/PixelLib/tree/master/src/main/java/com/emosewapixel/pixellib/commands) in PixelLib.