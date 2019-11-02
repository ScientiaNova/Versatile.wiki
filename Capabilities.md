# Overview

 PixelLib currently does not add any custom capabilities, however, it adds a custom implementation of IItemStackHander and IFluidStackHandler that are used by its generated machines.

## Improved Item Stack Handler
 The ImprovedItemStackHandler is a subclass of the regular ItemStackHanlder that:
 - implements ICapabilityProvider (which allows it to be used by PixelLib's generated machines)
 - lets you specify input-only and output-only slots
 - lets you easily get all its slots

## Fluid Stack Handler
 FluidStackHanlder is an implementation of IFluidStackhanlder that, similarly to ImprovedItemStackHanlder:
 - implements ICapabilityProvider (which allows it to be used by PixelLib's generated machines)
 - lets you specify input-only and output-only tanks
 - lets you easily get all its input and output tanks