# Tetromino
## Constructor(P2[][] rotations, boolean shift)
Rotations describes the possible rotations for this Tetronimo. It is used to initialize the instance variable rotations.   
Shift says if the center needs to be shifted during drawing by 5px (Half of the size of the grid coordinates) This is needed otherwise the blocks for the [L, J, T, Z, S] Tetronimos will be off center.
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
Initially set to (50, -20) or (55, -20) if the dot is in the middle of the block
### rotations :: P2[][] :: Constructor
These are the possible rotations a Tetromino can be in using the following diagram where the point is at 0, 0
![SRS Rotations](https://tetris.wiki/images/3/3d/SRS-pieces.png)
## Methods
### drop(double v, Map\<Integer[], Block\> bs) -> void :: Public
v is downwards velocity <br />
bs is the stack <br />
<br />
This method is in three parts <br />
See if the Tetromino can be locked onto the stack. <br />
If the Tetromino is not on the stack find the distance between the Tetromino and the stack. If that is less than v drop the blocks onto the stack. <br />
Finally, if neither of those two conditions happen drop all the blocks in the Tetromino with velocity v
### dropHard(Map\<Integer[], Block\> bs) -> void :: Public
bs is the stack <br />
<br />
Drop the blocks in this Tetromino as far down as they can go on the stack
### move(boolean d) -> void :: Public
d is the direction to move the Tetromino in, False: Left, True: Right <br />
<br />
Move all the blocks in the Tetromino in that direction. <br />
Make sure not to move the Tetromino past the sides of the well.
### rotate(boolean d) -> void :: Public
d is the direction to rotate the Tetromino, False: counterclockwise, True: clockwise
### paint(Graphics g) -> void :: Public
Paints the Tetromino using Graphics g
### lock(Map<Integer[], Block> bs) -> boolean :: Private
bs is the stack <br />
If the Tetromino is not on the stack it cannot be locked so return false. <br />
If the Tetromino can be locked then check if the proper amount of time have passed by looking at untilLock and LOCK_TIME. <br />
If the proper amount of time has passed then add the blocks in Tetromino to the stack and set locked to true to locked.