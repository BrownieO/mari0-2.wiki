# Components
A component is a module containing methods with logic for the actors.

## Structure
```lua
local Component = require "class.Component"
local MyComponent = class("category.myComponent", Component)

-- Define expected arguments with validation
MyComponent.argList = {
    {"argumentName", "validation|types", defaultValue},
    {"requiredArg", "required|number"},
    {"optionalArg", "string", "default"},
}

function MyComponent:initialize(actor, args)
    Component.initialize(self, actor, args)
    -- Custom initialization code
end

-- Component methods (called by the actor system)
function MyComponent:update(dt)
    -- Update logic
end

function MyComponent:someEvent(...)
    -- Event handling
end

return MyComponent
```