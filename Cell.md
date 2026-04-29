> This article sucks. It doesn't explain what's the role of this module on the library nor its interactions It should probably be replaced by automatic documentation.

Cell initializes tile layer variables and also handles the block bump animations.

## Functions

### bounce
#### Parameters (new!)
- direction `String` The direction to bump the tile into

Sets self.bounceTimer to 0 and updates self.direction

### bounceEase
Returns the eased value at time t using a quadratic ease in-out.

### draw
Passes bounceEase() to Tile:draw() when bounceTimer is less than bounceTime.

### drawFrame
Same as draw(), but calls Tile:drawFrame()

#### Parameters
* t `Number` A timer variable
* b `Number` The initial value
* d `Number` The change in value
* c `Number` The duration of the ease