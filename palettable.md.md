# palettable
The `palettable` component allows sprites to be recolored.

The actual recolor is performed by the shader of the `paletteShader` library. 

Currently, this feature is used by the Invincibility Star, which changes `self.actor.palette`, and by the fire form, which uses `defaultPalette`.

In the future, the `settingsLoader.lua` module will change the colors of each player.

## Structure
```lua
["misc.palettable"] = {
    imgPalette = {
        {252, 188, 176}, -- mario
        {252, 152,  56},
        {  0,   0,   0}
    },
    defaultPalette = { -- green mario
        {252, 188, 176},
        {92, 228,  48},
        {  0,   0,   0}
    }
},
```

## Properties

### imgPalette
- **Required**
- Type: `palette (sRGB 0-255)`

The palette of the actor's image file.

### defaultPalette
- Type: `palette (sRGB 0-255)`

Recolors the sprite to the desired initial palette.
