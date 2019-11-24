# Overview

 Materials are one of the two main parts of the [[Material System|Material-System]]. They hold the common properties for all items/blocks/fluids made from a certain, well, material.

# Parts

## Name

 Every material must have a name. It's the main thing used to distinguish materials from each other. Materials with the same name will be merged into the same one.

## Composition
 The composition determines which materials this one is made up of, whether it's in the sense of chemical compounds or alloys.

## Type Blacklist

 The Type Blacklist is a list of all the Object Types that items from this material won't be generated for.

### Blacklist Inversion

 The `invertBlacklist` variable lets you turn the blacklist into a whitelist, so it only generates items for the object types inside it.

## Properties
 Aside from the 4 things before this, materials don't really use regular field-based properties. Instead they use [[Properties]] stored inside of a map. PixelLib adds a plethora of material properties with getters and setters for them inside the material class.

### Texture Type
 Texture Types determine the folder of the textures for objects made from this material. This is only used if the Object Type doesn't use only a single texture.

### Color
 The color is the RGB integer used for coloring all the objects made from the material.

### Tier
 The Tier is just a generic property used for easily creating other properties. Generally the tier is the same as the mining level of tools made from the material and one less than the harvest tier of blocks made from it.

### Item Tier
 The Item Tier is the IItemTier used for creating tools from this material.

### Armor Tier
 The Armor Tier is the IArmorTier used for creating armor from this material.

### Element
 The Element is the chemical element that this material is a pure form of.

### Second Name
 The Second Name is another name for the material that's used in tags. This is for materials such as Aluminum/Aluminium, Tungstensteel/Tungsteel, etc.

### Standard Burn Time
 This is the burn time of an object made from this material that has the volume of 144mb.

### Compound Type
 The Compound Type determines whether this material is an alloy or compound. This is used for determining realistic properties such as mass, density, etc. Unless you're making a realistic tech mod, don't worry about this.

### Harvest Tier
 The Harvest Tier determines the resistance, hardness and harvest level of blocks made from this material.

### Density Multiplier
 Not much to describe here.

### Processing Multiplier
 The Processing Multiplier is the multiplier for the outputs of processing objects made from this material. E.g. how many items you'd ge when smelting an ore from this material.

### Refined Material
 The Refined Material is the material you get when processing this one.

### Fluid Temperature
 The Fluid Temperature, in the case of materials that just have fluids is the temperature of the generated fluid and in the case of materials that also have items is the temperature at which items from this material melt. No fluids will be generated if the fluid temperature is 0.

### Boiling Temperature
 The Boiling Temperature is just the temperature at which liquids made from this material boil. In most cases this doesn't do anything, but it's nice to have it if you're adding materials that are pure chemical elements.

### Boiling Material
 The Boiling Material is the material that a liquid made from this material turns into once it reaches the boiling temperature.

### Unrefined Color
 The Unrefined Color is the color of objects made from this material that aren't refined, such as ores.

### Alpha
 The Alpha is the transparency of this material. This is mostly used for fluids.

### pH
 The pH is simply the pH of fluids made from this material.

### Block Compaction
 The Block Compaction determines the shape of the recipe for blocks made from this material. If it's NONE then no block will be generated in the first place.

### Transition Properties
 The Transition Properties are used for material that by themselves shouldn't exist and instead should turn into another material after a certain amount. This property is mostly handy for generating realistic machine recipes. E.g. you can't just have Hydrogen (H), so you'd have 2 Hydrogen turn into Hydrogen Gas (H2) and the whole recipe would be balanced such that all the materials that have transition properties are converted.

### Has Ore
 This simply determines if the material should have an Ore generated.

### Is Gas
 This simply determines if the material's fluids are gases.

### Simple Processing
 This determines if the objects made from the materials can be processed in simple ways, such as smelting.

### Rod Output Count
 This determines how much Dust you get when processing a Rod. Of course, PixelLib doesn't add Rods, but this is here just so mods that do don't forget to keep this in mind.

### Display Type
 The Display Type is mainly used for mods that show the formula of materials, such as [Formula Tooltips](https://www.curseforge.com/minecraft/mc-mods/formula-tooltips). If a material just symbolizes a chemical group and isn't really sued for generating anything, use GROUP, otherwise use COMPOUND.

### Has Dust
 This determines whether Dust gets generated for this material.

### Main Item Type
 The Main Item Type is the Object Type used for generating the main items made from this material.

# Defaults
 Although there realistically aren't different types of materials in the sense of inheritance, there a default combinations of properties commonly used for creating materials. As such these defaults have their own builders. This includes:
 - Dust Materials - materials that generate dusts
 - Gem Materials - materials that generate gems and dusts
 - Ingot Materials - materials that generate ingot-based things and dusts, and are usually alloys
 - Fluid Materials - materials that just generate fluids
 - Group Materials - materials that just represent chemical groups and aren't meant to have objects generated
 - Transition Materials - materials that just represent an element and can't exist by themselves