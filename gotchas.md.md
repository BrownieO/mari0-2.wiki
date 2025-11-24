# Gotcha!

Gotchas are deliberate design choices that might confuse a developer or user.

## Palette
The game uses the palette of FCEUX [[1](https://github.com/BrownieO/mari0-2/commit/da208436a54437f42b6367306f28ca7c32b5448c)].

## Units
The game accepts dimensions in blocks per second. To use the values in the physics guide, multiply them by 16*60.

# Footguns

Footguns are like gotchas but more severe.

## Cache
Cache gets cleared while a map loads. Reading nil cache crashes the game (see [#18](https://github.com/BrownieO/mari0-2/issues/18)).