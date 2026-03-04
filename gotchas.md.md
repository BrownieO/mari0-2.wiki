# Gotcha!

Gotchas are deliberate design choices that might confuse a developer or user.

## Collisions
There are PhysObj Collision events for every direction. Note that :resolve() methods inside of them should receive a string with the **opposite** direction (see #12).

```lua
function isHurtByContact:leftCollision(dt, actorEvent, obj2)
    self:resolve("right", obj2)
end
```

## Save level format
The save formatter doesn't support line breaks right now.

## Units
The game accepts dimensions in blocks per second. To use the values in the physics guide, multiply them by 16*60.
To specify a jump height in pixels, use getRequiredHeight(+pixels, gravity) 

---

# Footguns
Footguns are like gotchas but more severe.

## Cache
Cache gets cleared while a map loads. Reading nil cache crashes the game (see [#18](https://github.com/BrownieO/mari0-2/issues/18)).

## Components
Duplicate components overwrite themselves(!)

## User generated content
If you make a mistake while creating the following content, the game will crash (see [#9](https://github.com/BrownieO/mari0-2/issues/9) and [Easter eggs](../easter-eggs)):
- Levels
- Player animation components
- Stamps
- Tilesets