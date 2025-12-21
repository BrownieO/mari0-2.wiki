Game is a class where a game can take place independently of the editor.

![Gameplay bugs](https://github.com/BrownieO/mari0-2/blob/master/other/pixel_tile_bug.png)

You can call the methods of the game instance from inside any component.

## Functions
### changeLevel (new!)
Takes a level path, tries to run the level file and passes it to Level:loadLevel()

### resetLevel (new!)
Passes the stored current level to Level:loadLevel()