## Tile Properties

### Collision Properties
- `collision`: Collision template (cube and slopes. check variables.lua)
- `exclusiveCollision`: Semi-solid collision sides (1=top, 2=bottom, 4=left, 8=right)
- `nonPortalable`

### Visual Properties
- `img`: Custom image file (overrides tilemap sprite)
- `delays`: Animation frame timings
- `quads`: Custom sprite frames

### Interactive Properties
- `coin`
- `holdsItems`: Can be bumped to release items
- `defaultItem`: Item type to release ("coin", etc.)
- `turnsInto`: Tile ID to change to when bumped
- `breakable`
- `water`
- `invisible`: TODO