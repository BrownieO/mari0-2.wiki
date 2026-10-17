Gui3 allows you to create windows and static GUIs using the box model. Check the folder to see each element and its parameters.

## Usage
```lua
-- Create the main canvas
self.canvas = Gui3.Canvas:new(0, 0, SCREENWIDTH, SCREENHEIGHT)
self.canvas.gui = defaultUI

-- Create an element. E.g. a white bar
self.myMenu = Gui3.Canvas:new(0, 0, SCREENWIDTH, 14)
self.myMenu.background = {1, 1, 1, 0.5}

-- Don't forget to parent it
self.canvas:addChild(self.myMenu)

-- Profit
```