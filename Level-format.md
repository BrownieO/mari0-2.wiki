Levels are described in Lua files with tables for tile layers, entities and properties.

## Tilemaps
You can load multiple tilesets per level. Also, you can assign a custom ID (lookup) to each tile on a per-level basis.

## Layers
- Each layer is a Lua array of tile lookups
- In the file, the layers look transposed i.e. rotated 90° clockwise and flipped horizontally.
- **The offset and movement feature is currently broken**

## Entities
Entities go on a separate table.

It contains the filename of each actor and their tile coordinates in rational numbers (1-indexed)

**New**: You can customize actor components.

## Properties 
- **backgroundColor**: `list (sRGB 0-255)`
- **music**: `string` (new!)

## Full structure
```lua
return {
    -- The tilesets
    tileMaps = {"tilemap1", "tilemap2"},
    
    -- Lookup table mapping level tile IDs to tilemap tiles
    lookups = {{tileMapIndex, tileID}, ...},
    
    layers = {{
        x = 0, y = 0,           -- Layer offset (broken)
        map = {                 -- Tile grid
            {topTileID, tileID, ..., bottomTileId},  -- Column 1
            {topTileID, tileID, ..., bottomTileId},  -- Column 2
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