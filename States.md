States are stackable instances where the action takes place.

They are loaded by Main using gameStateManager(), and halted by removing them from the gameStateManager.activeStates table. 

They can also communicate with Main by accessing the global scope.