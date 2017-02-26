# Block
## Instance Variables
### WIDTH, HEIGHT :: Integer :: Private
Used for painting the block. <br />
Currently these are set to 10 but this value can be changed once the GUI is started.
### cy :: Double :: Private
cy is the y coordinate on a continuous interval so that a block can fall at a velocity of less than 1 every frame.
### x, y :: Integer :: Public :: Constructor
x and y coordinates of an individual block, y is the floor(ry). <br />
These are not screen coordinates but game coordinates. <br />
X is always between 0 and 10, the width of the well. <br />
Y is always between 0 and 20, the height of the well, unless it is part of newly made shape. Then it will be 21 or 20. <br />
Also used with WIDTH and HEIGHT during paint to determine the screen corrdinates
### c :: Color :: Public :: Constructor
Used for painting the block.
## Methods
### drop(Double v) -> void :: Public
v is the velocity at which the Block is falling. <br />
v should always be between .01 and 20. The lower range can be changed once the GUI is started. <br />
Subtracts the velocity from the cy value and ceilings the result in order to obtain the new y value.
### drop(Integer l) -> void :: Public
l is the number of blocks to drop the block
Drops the y and cy values by l
This is used when blocks need to be instantly dropped like after a line clear or when a Shape is moving at a speed that dropping with a velocity would put the block inside another block
### move(boolean d) -> boolean :: Public
d is the direction the block wants to move in. False: Left, True: Right <br />
move the block in the described direction by 1 if it can. <br />
Return if the block moved or not
### paint(Graphics g) -> void :: Public
Paints the block to the screen using graphics g. <br />