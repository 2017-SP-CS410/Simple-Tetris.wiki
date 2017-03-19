Blocks are the elements that make up the stack.   
They consist of an X,Y ordered pair and a color.

## Instance Variables 
#### WIDTH, HEIGHT :: Integer
Used for painting the block and the math that is used for converting to and from screen coordinates and block coordinates.   
currently both should be set to 26 which is the (Width of the screen)/10 and the (Height of the screen)/20

#### x, y :: Integer :: Constructor
x and y coordinates of an individual block (grid coordinates)   
X is always between 0 and 9, the width of the well.   
Y is always between 0 and 20, the height of the well.   

#### c :: Color :: Constructor
This is the Color of the specific block