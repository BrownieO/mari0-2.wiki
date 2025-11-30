# Gotcha!

Gotchas are deliberate design choices that might confuse a developer or user.

## Collisions
There are PhysObj Collision events for every direction. :resolve() methods inside of them should receive a string with the **opposite** direction (see #12).

```lua
function isHurtByContact:leftCollision(dt, actorEvent, obj2)` self:resolve("right", obj2)` end
```

## Palette
The game uses the palette of FCEUX [[1](https://github.com/BrownieO/mari0-2/commit/da208436a54437f42b6367306f28ca7c32b5448c)]. (for me it's a hassle and I'd replace it by Nestopia's)

## Save level format
The save formatter doesn't support line breaks right now.

## Units
The game accepts dimensions in blocks per second. To use the values in the physics guide, multiply them by 16*60.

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