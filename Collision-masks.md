In this fork, physical collisions and "collision" events happen when both objects allow it. This is determined by a bitwise AND operation. I.e. both objects should have at least one bit in common.

## Categories and masks
Both are defined in variables.lua. Categories define what the objects are, and masks which categories they can collide with. The following pattern can be used on actor templates:
```lua
collisionGroup = VAR("collisionCategories").ENEMY,
collisionMask = VAR("collisionMasks").ENEMY,
```