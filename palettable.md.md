The `palettable` component requires a table with the palette of the actor's sprite.

It also admits the `defaultPalette` argument which recolors the sprite to the desired default.

The recolors are performed with the shader of the `paletteShader` library. 

Currently, the Invincibility Star state uses this feature by changing the `self.actor.palette` property.

## Structure
```lua
["misc.palettable"] = {
    imgPalette = {
        {252, 188, 176},
        {252, 152,  56},
        {  0,   0,   0}
    }
},
```