# Gotcha!

PhysObj `Collision` events have a direction, and `:resolve()` methods inside should receive a string with the **opposite** direction (see [#12](https://github.com/BrownieO/mari0-2/issues/12))
```lua
function isHurtByContact:leftCollision(dt, actorEvent, obj2)`
    self:resolve("right", obj2)`
end
```