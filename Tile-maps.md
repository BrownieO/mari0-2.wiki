## Tile Properties

### Collision Properties
- **collision**: `list`: hitbox template (i.e. cube, slope. Check variables.lua)
- **exclusiveCollision**: `number`: semi-solid collision sides (1=top, 2=right, 3=bottom, 4=left)
- **nonPortalable**: `boolean`

### Visual Properties
- **img**: `string` custom image file (overrides tilemap sprite)
- **delays**: `list` Animation frame timings
- **quads**: ???
- **invisible**: `boolean`

### Interactive Properties
- **coin**: `boolean`
- **holdsItems**: `boolean`: can be bumped to release items
- **defaultItem**: `string`: item type to release ("coin", etc.)
- **turnsInto**: `number` Tile ID to change to when bumped
- **breakable**: `boolean`
- **water**: `boolean`
- **lava**: `boolean`: kills stuff
- **noteblock**: `boolean`: makes stuff bounce