# Overview

 Fluid Materials are a type of Materials meant for generating fluids. By default liquids are generated, but when they have the `IS_GAS` tag, gases are generated. (note: this isn't currently implemented as adding gases isn't so simple in the current version of forge).

# Special Properties

 Fluid Materials have a couple of special properties for the fluids generated from them.

## Temperature

 This is the temperature of the fluid measured in Kelvin. If it's too hot, players standing in it will be damaged.

## Boiling Material

 The Boiling Material is the Material that the fluid gets converted to when it boils. The fluid boils when it reaches the temperature of the Boiling Material

## Alpha

 The Alpha is the transparency of the generated fluid. It can have a value between 0 and 0xFF.

## pH

 The pH value of a fluid is mainly meant to be used by tech mods. When the pH isn't 7 the player starts taking damage over time.