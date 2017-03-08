# Tetromino
## Constructor(P2[][] rotations, P2 start, Color c)
Rotations describes the possible rotations for this Tetronimo. It is used to initialize the instance variable rotations.   
c describes the Color of the Tetronimo and sets the instance variable of the same name.

## Static Factores
Create a static factory for each of the Tetrominos L, I, J, Z, T, S, O

## Instance Variables
### rotationState :: Integer 
Describes which rotation the Tetronimo is currently in. This is taken mod # of rotations internally.

### current :: P2 :: Constructor 
This is the current position (screen coords) of the grab point of the Tetronimo (The dot in the diagram bellow).

### rotations :: P2[][] :: Constructor
These are the possible rotations a Tetromino can be in using the following diagram where the point is at 0, 0 and the coordinates are the upper left part of the square.    
Make sure that the block that has 0,0 uses block coordinates to describe the blocks around this coordinate.(Grid coordinate system for defining the tetromino's.)    
[https://tetris.wiki/images/3/3d/SRS-pieces.png Rotations]

### c :: Color :: Constructor 
This is the color the Tetronimo

## Methods
### drop(gameState gs) -> boolean :: Public 
Add the gravity that is inside the gameObject and add it to the y instance variable.   
Check for intersections and return true if blocked, then pull back till your above the stack.   

### horizontalMove(boolean d, gameState gs) -> void :: Public 
d is the direction to move the Tetromino in, False: Left, True: Right    
Add or subtract 1(block width=10) (Remember we are in pixel coordinates) from the current x depending on if we are moving left or right.   
Check if there has been an intersection   
If there was undo what you did before checking for intersections

### rotate(boolean d, gameState gs) -> void :: Public 
d is the direction to rotate the Tetromino, False: counterclockwise, True: clockwise   
Change the rotation state and if it caused and intersection then rotate it back.

### intersect(gameState gs) -> boolean :: Public
Take our current position turn it into grid coordinates then add it to all the positions dictated by the current rotation.(When your converting always round up.)   
Make sure you don't go pass 0<=x<=9 or y>21.   
If any of the grid coordinates are in stack and not null return true because there was an intersection.   
If not return false.