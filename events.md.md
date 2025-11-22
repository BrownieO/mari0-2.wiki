# Events
Events are the communication method used between components, systems and Löve.

In systemic programming, it is bad practice to perform actions directly on other objects.
Instead, here an object only needs to send a message. Then, the receiving objects act by themselves.

Note that the `dt` and `actorEvent` parameters aren't always necessary.

## Triggering events
```lua
actor:event("eventName", dt, param1, param2)
```
## Handling events
```lua
-- Component method that responds to events
function myComponent:eventName(dt, actorEvent, param1, param2)
    -- Handle the event
end
```