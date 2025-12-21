States are stackable container instances where the actual action takes place.

They are required, initialized and then loaded by Main using gameStateManager().

Main can also halt states by removing them from the gameStateManager.activeStates table. 

Conversely, states can communicate with Main by setting global variables.