States are stackable container instances where the actual action takes place.

They are required, initialized and then loaded by Main using gameStateManager().

Main can also halt states by removing them from the gameStateManager.activeStates table. The new winOnContact component flags Main to do this by setting exitEditor to true.