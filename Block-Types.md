# Overview

 Block Types are an implementation of [[Object Type|Object-Types]] meant for generating blocks and block items.

# Special Properties

 On top of the properties that all Object Types have, Block Types have a few extra properties relating to the generated block and block item.

## Block Properties

 These are the properties of the block that's generated from this object type and a material.

## Item Constructor

 This is the constructor for the block item that gets generated for the corresponding generated block.

## BlockState JSON Builder

 `buildBlockStateJson` is a property that holds a function that builds the blockstate JSON for the generated Block.