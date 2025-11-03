# Gotcha!

## Palette
The game uses the palette of FCEUX [[1](https://github.com/BrownieO/mari0-2/commit/da208436a54437f42b6367306f28ca7c32b5448c)].

## Collisions
PhysObj `Collision` events have a direction. Inside, `:resolve()` methods should receive a string with the **opposite** direction (see [#12](https://github.com/BrownieO/mari0-2/issues/12)).
```lua
function isHurtByContact:leftCollision(dt, actorEvent, obj2)`
    self:resolve("right", obj2)`
end
```

## Cache
Cache gets cleared while a map loads. Reading nil cache crashes the game (see [#18](https://github.com/BrownieO/mari0-2/issues/18)).