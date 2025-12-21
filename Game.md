Game is a class where a game can take place independently of the editor.

You can call the methods of the game instance from inside any component.

## Functions
### changeLevel (new!)
Takes a level path, tries to run the level file and passes it to Level:loadLevel()

### resetLevel (new!)
Passes the stored current level to Level:loadLevel()