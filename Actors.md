Actors include both player power-up forms and other entities. Their creation needs templates with properties and components.

## Template structure
```lua
return {
    width = 12,
    height = 12,
    img = "img/actors/my_actor.png",
    quadWidth = 16,
    quadHeight = 16,
    centerX = 8,
    centerY = 9,
    --static = true,
    --collisionGroup = VAR("collisionCategories").ENEMY,
    --collisionMask = VAR("collisionMasks").ENEMY
    
    components = {
        ["folder.componentName"] = { key = "value" },
    }
}
```