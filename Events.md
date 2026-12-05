Events are the communication method used between components within an actor, two different actors, game systems and LÖVE.

In systemic programming, it is bad practice to perform actions directly on other objects.
Instead, here an object only needs to send a message. Then, the receiving object acts by itself.

The `dt` and `actorEvent` parameters aren't mandatory. You can include the dt only or both parameters.

## Triggering events
```lua
self.actor:event("eventName", dt, param1, param2)
```
## Handling events
```lua
function myComponent:eventName(dt, actorEvent, param1, param2)
    -- Handle the event
end
```

## actorEvent
actorEvent is an object that serves to coordinate components.

See `class/Actor.lua:43-62` and `class/ActorEvent.lua`.
### Methods
- **actorEvent:bind("after", func)**: executes a function after all components execute
- **actorEvent:setValue(name, value, priority)**: bids for an actor property change with a priority value. The highest bidder wins.
- **actorEvent.returns** `boolean`
- **actorEvent.actor**