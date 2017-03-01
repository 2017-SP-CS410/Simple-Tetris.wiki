# Block
## Instance Variables
### WIDTH, HEIGHT :: Integer :: Private
Used for painting the block. <br />
Currently these are set to 10 but this value can be changed once the GUI is started.
### x, y :: Integer :: Public :: Constructor
x and y coordinates of an individual block, y is the floor(ry). <br />
These are not screen coordinates but game coordinates. <br />
X is always between 0 and 10, the width of the well. <br />
Y is always between 0 and 20, the height of the well, unless it is part of newly made shape. Then it will be 21 or 20. <br />
Also used with WIDTH and HEIGHT during paint to determine the screen corrdinates
### c :: Color :: Public :: Constructor
Used for painting the block.
## Methods
### paint(Graphics g) -> void :: Public
Paints the block to the screen using graphics g. <br />