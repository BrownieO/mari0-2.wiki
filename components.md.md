# Components
A component is a module containing methods with logic for the actors.

Each component must perform a specific and reusable role on an actor, and each task should be prompted by an event.

## Structure
```lua
local Component = require "class.Component"
local myComponent = class("category.myComponent", Component)

-- Define expected arguments with validation
myComponent.argList = {
    {"argumentName", "validation|types", defaultValue},
    {"requiredArg", "required|number"},
    {"optionalArg", "string", "default"},
}

function myComponent:initialize(actor, args)
    Component.initialize(self, actor, args)
    -- Custom initialization code
end

-- Component methods (called by the actor system)
function myComponent:update(dt)
    -- Update logic
end

function myComponent:someEvent(...)
    -- Event handling
end

return myComponent
```