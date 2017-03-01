# Block
## Instance Variables
### WIDTH, HEIGHT :: Integer :: Private
Used for painting the block. <br />
Currently these are set to 10 but this value can be changed once the GUI is started.
### x, y :: Integer :: Public :: Constructor
x and y coordinates of an individual block. These are in grid coordinates (pixel coordinates/10). <br />
These are not screen coordinates but game coordinates. <br />
X is always between 0 and 9, the width of the well. <br />
Y is always between 0 and 21, the height of the well, unless it is part of newly made shape. Then it will be 0 or 1. <br />
Remember that 21 is bottom of the well
Also used with WIDTH and HEIGHT during paint to determine the screen coordinates
### c :: Color :: Public :: Constructor
Used for painting the block.
## Methods
### paint(Graphics g) -> void :: Public
Paints the block to the screen using graphics g. <br />