## Tile Properties

### Collision Properties
- **collision**: `list` hitbox template (e.g. cube, slope, etc. Check variables.lua)
- **exclusiveCollision**: `number`: semi-solid collision sides (1=top, 2=right, 3=bottom, 4=left)

### Portal properties
- **nonPortalable**: `boolean`

### Interactive Properties
- **coin**: `boolean`
- **breakable**: `boolean` can be broken by a bump
- **defaultItem**: `string`: entity type to release (e.g. "coin", "mushroom" etc.)
- **holdsItems**: `boolean`: can be bumped to release items
- **turnsInto**: `number` tile ID to change into when bumped
- **lava**: `boolean`: kills stuff
- **noteblock**: `boolean`: makes entities bounce
- **water**: `boolean`

### Visual Properties
- **img**: `string` overrides tile image with a sprite sheet file
- **delays**: `list` seconds per frame
- **quads**: ???
- **invisible**: `boolean`