Gui3 allows you to create windows and static GUIs using the box model.

## Usage
```lua
-- Create a canvas
self.canvas = Gui3.Canvas:new(0, 0, SCREENWIDTH, SCREENHEIGHT)
self.canvas.gui = defaultUI

-- Add stuff to it
self.myMenu = Gui3.Canvas:new(0, 0, SCREENWIDTH, 14)
self.myMenu.background = {1, 1, 1, VAR("editor").myMenuAlpha}

self.canvas:addChild(self.myMenu)

-- Profit
```