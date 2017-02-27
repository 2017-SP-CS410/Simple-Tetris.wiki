# Rotation Strategy
Using the Strategy Patter to deal the rotations of Tetrominos.
## Interface
There are only 2 methods inside of Rotate
### rotate(boolean d, Block[] stack) -> void :: Public :: Abstract
b is the direction of rotation, False: counterclockwise, True: clockwise <br />
stack is the current stack <br />
<br />
This is the method does the actual rotation of each Tetromino and is specific to each Tetromino. <br />
Start by checking if its a good rotation (Meaning it doesn't hit the stack). If the rotation does hit the stack ask kick if the rotated Tetromino can be kicked anywhere.
If kick returns false then don't rotate the Tetromino
### kick(boolean d, Block[] rotated, Block[] stack) -> boolean :: Public
d is the direction of rotation, False: counterclockwise, True: clockwise <br />
rotated is the blocks of the Tetromino after it is rotated <br />
stack is the current current stack <br />
This method tries to shift the Tetromino to a near by spot. <br />
Look at this page for information as to how its going to work. <br />
[[Kicking]]
## Classes
There is one Rotation class for each of the Tetrominos. <br />
The rotation for each of the Tetrominos is discribed in this picture <br />
Note that the O Tetromino should never be kicked <br />
![SRS Rotations](https://tetris.wiki/images/3/3d/SRS-pieces.png)