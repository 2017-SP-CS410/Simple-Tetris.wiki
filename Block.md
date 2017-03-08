# Block 
### Instance Variables 
#### WIDTH, HEIGHT :: Integer :: Public
Used for painting the block.  
Currently these are set to 10 but this value can be changed once the GUI is started.

#### x, y :: Integer :: Public :: Constructor
x and y coordinates of an individual block. These are in grid coordinates (pixel coordinates/10).  
These are not screen coordinates but game coordinates.  
X is always between 0 and 9, the width of the well.   
Y is always between 0 and 21, the height of the well, unless it is part of newly made shape. Then it will be 0 or 1.    
Remember that 21 is bottom of the well   
Also used with WIDTH and HEIGHT during paint to determine the screen coordinates