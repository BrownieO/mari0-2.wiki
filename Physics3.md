Physics3 not only provides PhysObjs, but also draws them and makes the level, the portals and their particles. 

> Physics libary thing with pixel collisions, modified for Mari0 2 (to the point of having to backport it if I wanna use it somewhere else). Feel free to use it, MIT License

## Structure
<figure role="group">
<img src="https://github.com/BrownieO/mari0-2/blob/master/other/Physics3.jpg" alt="Physics3 diagram">
<figcaption>
<p><b>Reference</b></p>
<ul>
  <li>Solid: Requires</li>
  <li>Dashed: Creates instance</li>
  <li>Dotted: Reads data</li>
</ul>
</figcaption>
</figure>

## Main loop
`World:update()`calls the update functions of everything.

Plus, it calls `PhysObj:resolveCollisions`, which produces the following chain of events:
1. `PhysObj:<dir>ColCheck()`: Fires all tracers on the specified direction
2. `tracer:trace()` Calls the next function for each pixel
3. `world:checkCollision()` Handles portals and can call itself. Ends up calling the next function
4. `PhysObj:checkCollision()` Uses `util:poinInRectangle()`
5. If true, `PhysObj:<dir>Collision()`, which fires events and can receive an overriding response
6. If false, `PhysObj:<dir>ColResolve()`