Events are the communication method used between actors, components, systems and Löve.

See, performing actions directly on other objects is bad practice in systemic programming.

Instead, an object sends a message and the receiving object acts.

## Triggering events
```lua
actor:event("eventName", dt, param1, param2)
```
## Handling events
```lua
-- Component method that responds to events
function MyComponent:eventName(dt, actorEvent, param1, param2)
    -- Handle the event
end
```