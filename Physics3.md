Physics3 not only provides PhysObjs, but also draws them and makes the level, the portals and their particles. 

> Physics libary thing with pixel collisions, modified for Mari0 2 (to the point of having to backport it if I wanna use it somewhere else). Feel free to use it, MIT License

## Structure
<figure role="group">
<img src="https://github.com/BrownieO/mari0-2/blob/master/other/Physics3.jpg" alt="Physics3 diagram">
<figcaption>
<p><b>Reference</b></p>
<ul>
  <li>Solid line: Requires</li>
  <li>Dashed line: Creates instance</li>
  <li>Dotted line: Reads data</li>
</ul>
</figcaption>
</figure>

## Role of modules
- Some classes are the physic bodies
- Other classes are containers that extend other classes or fire their update methods:
    - Cell: extends tiles with bump effect
    - Level: extends world. Adds the camera and aesthetic properties and handles the lifetime of entities and tile transformations

## Tracers
Entities use tracers to act upon collisions with tiles of arbitrary shapes. Each one runs a formula to check a point in a rectangle every pixel. There are 2 problems:
1. The performance is O(N²) until quad trees are implemented
    - Mari0 did only one check per entity, thus no optimization was done
2. Entities still walk on ramps with their corners instead of their centers

## Main loop
`World:update()`calls the update functions of everything.

Plus, it calls `PhysObj:resolveCollisions`, which produces the following chain of events:
1. `PhysObj:<dir>ColCheck()`: fires all tracers on the specified direction
2. `tracer:trace()`: calls the next function for each pixel
3. `world:checkCollision()`: handles portals and can call itself. Ends up calling collision checks for every body.
4. `PhysObj:checkCollision()`: uses `util:poinInRectangle()`
5. If true, `PhysObj:<dir>Collision()`: fires events and can receive a response to mute the next function
6. If false, `PhysObj:<dir>ColResolve()`: get pushed

> TODO
> - Specify which functions round the coordinates