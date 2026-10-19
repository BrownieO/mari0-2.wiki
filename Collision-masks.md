In this fork, physical collisions and "collision" events happen when both objects allow it.

## Groups and masks
Both are defined in variables.lua. Groups define what the objects are, and masks which categories they can collide with. The following pattern can be used on actor templates:
```lua
collisionGroup = VAR("collisionCategories").ENEMY,
collisionMask = VAR("collisionMasks").ENEMY,
```

## Technical
Categories are a single bit. Masks are bitmasks.

Collisions are allowed by three bitwise AND operations. I.e. the bits of both objects should be in the bitmask of the other