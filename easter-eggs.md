# Easter eggs

### componentLoader.lua
```lua
-- clean up the string

path = path:gsub("/", ".") -- replace / with .
path = path:sub(1, -5) -- remove .lua
name = path:sub(12) -- really?
```

### lib/class/Level.lua
```lua
function Level:update(dt)
    self.timeLeft = math.max(0, self.timeLeft-(60/42)*dt) -- that's 42.86% more second, per second!
```

### lib/Gui3/Element.lua
```lua
assert(self ~= element, "You can't add an element to itself. That's stupid.")
```

### lib/Physics3/Layer.lua
```lua
function Layer:update(dt)
    if self.movement == "sinethefuckout" then
        self.movementTimer = self.movementTimer + dt

        self.yOffset = math.sin(self.movementTimer)*8
    end
```

### lib/Physics3/TileMap.lua
```lua
assert(tileMapCode, string.format("Map tried to tell me that it uses the tilemap \"%s\" but we all know that's bullshit because that tilemap's settings.lua doesn't exist.", name))
```

### lib/Physics3/TileMap.lua
```lua
assert(stampMap.paddings[i] <= compareTo, string.format("StampMap \"%s\" from the TileMap \"%s\" had a padding[%s] bigger than its own size. I hope I don't have to explain how nonsensical that is.", stampMap.name, name, i))
```

### mappacks/smb3/settings.lua
```lua
return {
    name = "It's the Super Mario Brothers Super Show!",
    description = "Dada-da, dada-da, Da! Swing your arms from side to side c'mon it's time to go do the multi-line!",
```

### util.lua
```lua
-- this is really bad and only works for what I am doing with it
local function escapeStr(str)
    return str:gsub("\\", "\\\\")
end
```