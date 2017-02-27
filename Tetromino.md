# Tetromino
## Constructor(Character c)
The Character c given to the constructor can be one of 7 possiblities ["I","J","L","O","S","T","Z"] for the 7 Tetrominos.
It is then used to get the X,Y pair and Color out of TETROMINO_COORDINATES and TETROMINO_COLORS respectively to create the blocks of that Tetromino.
Additionally the Character c is used to grab the proper Rotation Stratagy out of TETROMINO_ROTATIONS for r.
## Instance Variables
### TETROMINO_COORDINATES :: Map\<Character, Integer[][]\> :: Private
This is a Hash Table with a Character as the key and the value being an array of x,y pairs that represent the coordinates for each of the four blocks in a Tetromino.
### TETROMINO_COLORS :: Map\<Character, Color\> :: Private
This is a Hash Table with a Character as the key and the value being the Color for a Tetromino
### TETROMINO_ROTATIONS :: Map\<Character, Rotate\> :: Private
This is a Hash Table with a Character as the key and the value being the Rotation Stratagy for a Tetromino
### LOCK_TIME :: Integer :: Private
LOCK_TIME is the amount of times that lock should be called before the Tetromino actually locks into place. This allows a player to move the Tetromino across the stack. <br />
This is currently set to 20 but could change once GUI is started.
### untilLock :: Integer :: Private
untilLock is the number of times lock has been called so far
### locked :: boolean :: Private
A boolean condition to check if this Tetromino has been locked or not
### blocks :: Block[] :: Public
The Array of Blocks that make of the Tetromino
### r :: Rotation :: Public
The Rotation Stratagy for that Tetromino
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
### init_cor() -> Map\<Character, Integer[][]\> :: Private
Used to instantiate TETROMINO_COORDINATES <br />
Use the left most column in the picture below to create the coordinates. <br />
The bottom of the Tetromino should be at y=21 <br />
And x=4 for the middle piece
### init_col() -> Map\<Character, Color\> :: Private
Used to instantiate TETROMINO_COLORS <br />
Use the left most column in the picture below for the colors
### init_rot() -> Map\<Character, Rotate\> :: Private
Used to instantiate TETROMINO_ROTATIONS <br />
Match the character with an instance of the corresponding Rotation Strategy. <br />
<br />
![SRS Rotations](https://tetris.wiki/images/3/3d/SRS-pieces.png)