# Easter eggs

### lib/Gui3/Element.lua
```lua
assert(self ~= element, "You can't add an element to itself. That's stupid.")
```

### lib/Physics3/TileMap.lua
```lua
assert(tileMapCode, string.format("Map tried to tell me that it uses the tilemap \"%s\" but we all know that's bullshit because that tilemap's settings.lua doesn't exist.", name))
```

### lib/Physics3/TileMap.lua
```lua
assert(stampMap.paddings[i] <= compareTo, string.format("StampMap \"%s\" from the TileMap \"%s\" had a padding[%s] bigger than its own size. I hope I don't have to explain how nonsensical that is.", stampMap.name, name, i))
```