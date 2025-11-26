This repo includes utility scripts to help you create content for the game.

## Running
1. Install Python. Ensure it's added to PATH
2. Download the scripts from [utilities](https://github.com/BrownieO/mari0-2/tree/master/utilities)
3. Open a terminal
4. Open a script with the terminal
5. Follow the instructions on screen

## Reference
### Level OCR
This script reads an image of a full level and converts it into an array of tile IDs, which you can paste on a level file.

It also can output an image of all the unique tiles in order, so you can write the tile lookup table.

You need to make the background of the level image into a solid color and also erase all the entities beforehand. The folder contains example images.

### Number grid
This script generates an image of a grid with each cell numbered.

This is useful to author tilesets, etc.

### Update level
This script tries to update a Mari0 tile list to use the Mari0 2 format. The folder contains an example list of width 240.