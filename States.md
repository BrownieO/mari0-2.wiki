States are stackable instances where the actual action takes place.

They are loaded by Main using gameStateManager(), and halted by removing them from the gameStateManager.activeStates table. 

Conversely, states can communicate with Main by setting global variables.