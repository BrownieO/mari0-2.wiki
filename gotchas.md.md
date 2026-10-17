# Gotcha!

Gotchas are deliberate design choices that might confuse a developer or user.

> TODO: All tiles of the same ID can get replaced

## Collisions
### Events
There are PhysObj Collision events for every direction. Note that :resolve() methods inside of them should receive a string with the **opposite** direction (see #12).

```lua
function isHurtByContact:leftCollision(dt, actorEvent, obj2)
    self:resolve("right", obj2)
end
```

### ColCheck
PhysObj:topColCheck() and PhysObj:bottomColCheck() have the same comparison sign, and changing it breaks physics.

## Palette
The game was changed to use Nestopia's palette so adding sprites is easier.
This choice was consulted, as it's break from Maurice's Mari0 and Mari0 2.

## Save level format
The level file formatter doesn't export beautified files right now.

## Units
* The game now accepts dimensions in **pixels per second**. To use the values in the physics guide, multiply them by 16*60.
* To specify a jump height in pixels, use getRequiredHeight(+pixels, gravity) 
* 1 Mario tile = 32 Hammer units = 81.28 cm. 
* 800 hu/s² ≈ 9.8 m/s²

---

# Crashes

## Cache
Cache gets cleared while a map loads. Reading nil cache crashes the game (see [#18](https://github.com/BrownieO/mari0-2/issues/18)).

## Components
Duplicate components overwrite themselves(!)

## User generated content
The game will intentionally crash when mistakes are found on the following content:
- Levels
- Player animations
- Stamps
- Tilesets