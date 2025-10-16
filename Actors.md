# Actors
Actors encompass both player characters and NPCs. Their templates contain properties and components.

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
    
    components = {
        ["folder.ComponentName"] = { key = "value" },
    }
}
```