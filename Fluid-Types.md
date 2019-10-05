# Overview

 Fluid Types are an implementation of [[Object Type|Object-Types]] that generate a fluid, a fluid block and a bucket item to hold the fluid.


# Special Properties

 Aside from the properties that all Object Types have, Fluid Types have extra properties for the 3 different things they generate.

## Block Constructor

 This property holds the constructor for the fluid block that gets generated for the corresponding fluid.

## Bucket Constructor

 This property holds the constructor for the bucket item that gets generated for the corresponding fluid.

## Overlay Texture

 The Overlay Texture is the resource location to the texture that gets overlayed on top of the main fluid texture.

## Fill Sound

 The Fill Sound is that sound that's made when bucketing the fluid.

## Empty Sound

 The Empty Sound is the sound made when emptying the generated bucket item.

## Location Base

 The Location Base is the location of the base of the resource location for the still and flowing fluid texture.

## Fluid Color

 The Fluid Color is a property that hold a function which creates the color of the generated fluid, taking into account transparency.

## BlockState JSON Builder

 `buildBlockStateJson` is a property that holds the function for generating the blockstate JSON for the generated fluid block.

## Fluid Property Functions

 Fluid Types have a separate property that holds a function for creating every property of the generated fluid. This includes:
* temperature
* luminosity
* whether it's gaseous or not
* density
* viscosity