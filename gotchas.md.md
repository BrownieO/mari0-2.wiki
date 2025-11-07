# Gotcha!

## Palette
The game uses the palette of FCEUX [[1](https://github.com/BrownieO/mari0-2/commit/da208436a54437f42b6367306f28ca7c32b5448c)].

## Cache

## Units
In scripts, dimensions are expressed in blocks per second. To use the values in the physics guide, divide them by (1/60)*16.

# Footguns

## Cache
Cache gets cleared while a map loads. Reading nil cache crashes the game (see [#18](https://github.com/BrownieO/mari0-2/issues/18)).