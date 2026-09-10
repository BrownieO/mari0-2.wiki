States, A.K.A. "screens", are stackable instances where part of the action takes place. I.e. the game, editor UI, menus, etc.

They are loaded by Main by using gameStateManager(), and halted by removing them from the gameStateManager.activeStates table. 

They can also communicate with Main by accessing the global scope.