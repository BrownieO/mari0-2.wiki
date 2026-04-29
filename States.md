States, A.K.A. "screens", are stackable instances where part of the action takes place. E.g. game, editor, menus, etc.

They are loaded by Main using gameStateManager(), and halted by removing them from the gameStateManager.activeStates table. 

They can also communicate with Main by accessing the global scope.