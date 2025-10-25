# Level format
The level format is composed entirely of Lua arrays with tilemaps, coordinates and properties. It's improved over the prequel's.

## Tilemaps
You can load multiple tilesets. Also, you can assign a custom ID to each tile on a per-level basis.

## Layers
- Each layer is a Lua array
- The array results in a level rotated 90° clockwise and flipped horizontally.
- **The offset feature is currently broken**

## Entities
Entities go on a separate table.

It contains the filename of each actor and its tile coordinates in rational numbers (1-indexed)

I also added support for changing its properties.

## Properties 
- backgroundColor: `list (sRGB 0-255)`
- music: `string`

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
        {type = "entityType", x = tileX, y = tileY, components = {["folder.componentName"] = value}},
        ...
    },
    
    backgroundColor = {r, g, b},
    music = "music-name"
}
```