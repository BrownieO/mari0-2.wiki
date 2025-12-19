## Functions

### bounce
Sets bounceTimer to 0.

### draw
Handles the bouncing animation using bounceEase() when bounceTimer is less than bounceTime.

## drawFrame
Same as draw(), but also takes and returns a frame.

### bounceEase
Returns the eased value at time t using a quadratic ease in-out.

#### Parameters
* t `Number` A timer variable
* b `Number` The initial value
* d `Number` The change in value
* c `Number` The duration of the ease