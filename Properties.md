# Overview
 [[Materials]] and [[Object Types]] don't use regular field-based properties, nor can be inherited for adding extra properties, but instead hold a map of properties. This system allows for merging 2 materials or object types with the same name without breaking the second one due to being of different subclasses, it makes it so that individual instances hold less data, it lets you easily add in your own custom properties, all at the cost of not as much type-safety (due to type erasure).

# Parts
 Every property has:
 - a name in the form of a resource location. Properties with the same name get merged when merging materials, so in most cases you're better off using your mod id as the namespace. You should only use PixelLib's mod id for things that multiple mods use and have an agreed upon type, such byproducts.
 - a merge function that determines the value when merging 2 materials or object types with the same name
 - a predicate for determining what is a valid value for a property
 - a function for getting a default value

# Setting Properties
 Properties can be set before or after registering the material or object type. You set it before registering if you intend for it to be registered and you set it afterwards if you want to perform an override to the property of the base instance. However, make sure that you aren't breaking any other mod when doing the latter.