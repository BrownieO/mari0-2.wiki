# Level format
The level format is composed entirely of plain Lua arrays with coordinates and properties. It's improved over the prequel's.

## Tilemaps
You can load multiple tilesets. Also, you can assign a custom ID to each tile on a per-level basis.

## Layers
There can be multiple tile arrays on a single level. Be wary that their offset feature is currently broken.

## Entities
Entities go on a separate table. It contains the filename of each actor and its tile coordinates in rational numbers.

## backgroundColor 
A sRGB 0-255 tristimulus array.

## Full structure
```lua
return {
    -- The tilesets
    tileMaps = {"tilemap1", "tilemap2"},
    
    -- Lookup table mapping level tile IDs to tilemap tiles
    lookups = {{tileMapIndex, tileID}, ...},
    
    layers = {{
        x = 0, y = 0,           -- Layer offset
        map = {                 -- Tile grid
            {tileID, tileID, ...},  -- Column 1
            {tileID, tileID, ...},  -- Column 2
            ...
        }
    }},
    
    entities = {
        {type = "entityType", x = tileX, y = tileY},
        ...
    },
    
    backgroundColor = {r, g, b},  -- RGB values 0-255
}
```