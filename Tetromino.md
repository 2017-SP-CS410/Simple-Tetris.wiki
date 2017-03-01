# Tetromino
## Constructor(P2[][] rotations, Color c, boolean shift)
Rotations describes the possible rotations for this Tetronimo. It is used to initialize the instance variable rotations.   
Shift says if the center needs to be shifted during drawing by 5px (Half of the size of the grid coordinates) This is needed otherwise the blocks for the [L, J, T, Z, S] Tetronimos will be off center.
c describes the Color of the Tetronimo and sets the instance variable of the same name.
## Instance Variables
### lockTime :: Integer
lockTime is the amount of times that lock should be called before the Tetromino actually locks into place. This allows a player to move the Tetromino across the stack. <br />
This is currently set to 20 but could change once GUI is started.
### untilLock :: Integer
untilLock is the number of times lock has been called so far
### locking :: Boolean
A boolean condition to check say if the Tetronimo is in the loocking process.
### rotationState :: Integer
Describes which rotation the Tetronimo is currently in. This is the first index of rotations
### current :: P2
This is the current position of the grab point of the Tetronimo (The dot in the diagram bellow).   
Initially set to (50, -15) or (55, -15) if the dot is in the middle of the block
### rotations :: P2[][] :: Constructor
These are the possible rotations a Tetromino can be in using the following diagram where the point is at 0, 0 and the coordinates are the upper left part of the square.
![SRS Rotations](https://tetris.wiki/images/3/3d/SRS-pieces.png)
### c :: Color :: Constructor
This is the color the Tetronimo
## Methods
### drop(double v, Block[][] stack) -> void :: Public
v is downwards velocity <br />
stack is the current stack <br />
<br />
If the Tetronimo is in the locking state do one of two things and don't do anything else
   
* Tell the Tetronimo to lock if untilLock == 0   
* Decrement untilLock by 1   

Add v to current y position   
Check for intersections   
If there was an intersection remove v from current y position and move the blocks down as far as they can go
### horizontalMove(boolean d) -> void :: Public
d is the direction to move the Tetromino in, False: Left, True: Right <br />
<br />
Add or subtract 10 (Remember we are in pixel coordinates) from the current x depending on if we are moving left or right.   
Check if there has been an intersection   
If there was undo what you did before checking for intersections
### rotate(boolean d) -> void :: Public
d is the direction to rotate the Tetromino, False: counterclockwise, True: clockwise
Add or subtract 1 from the rotationState depending on the direction of rotation.   
Check if there has been a intersection
Undo what you did before the intersection if there was an intersection
### intersect(Block[][] stack) -> boolean :: Public
Derive the grid coordinates using the rotationState, rotations, and current.   
If any of the grid coordinates are in stack and not null return true because there was an intersection.   
If not return false.
### lock(Block[][] stack) -> boolean :: Private
stack is the current stack <br />
    
Derive the grid coordinates using the rotationState, rotations, and current.  
Add blocks to the stack using the grid coordinates and the color.
### paint(Graphics g) -> void :: Public
Paints the Tetromino using Graphics g