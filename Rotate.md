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
This method tries to shift the tetromino to a near by spot. <br />
Look at this page for imformation as to how its going to work.
[[Kicking]]
## Classes