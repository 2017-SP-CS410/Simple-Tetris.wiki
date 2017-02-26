# Shape
## Constructor(Character c)
The Character c given to the constructor can be one of 7 possiblities ["I","J","L","O","S","T","Z"] for the 7 Tetrominos.
It is then used to get the X,Y pair and Color out of SHAPE_COORDINATES and SHAPE_COLORS respectively to create the blocks of that shape.
Additionally the Character c is used to grab the proper Rotation Stratagy out of SHAPE_ROTATIONS for r.
## Instance Variables
### SHAPE_COORDINATES :: Map\<Character, Integer[][]\> :: Private
This is a Hash Table with a Character as the key and the value being an array of x,y pairs that represent the coordinates for each of the four blocks in a Tetromino.
### SHAPE_COLORS :: Map\<Character, Color\> :: Private
This is a Hash Table with a Character as the key and the value being the Color for a Tetromino
### SHAPE_ROTATIONS :: Map\<Character, Rotate\> :: Private
This is a Hash Table with a Character as the key and the value being the Rotation Stratagy for a Tetromino
### LOCK_TIME :: Integer :: Private
LOCK_TIME is the amount of times that lock should be called before the shape actually locks into place. This allows a player to move the Tetromino across the stack. <br />
This is currently set to 20 but could change once GUI is started.
### untilLock :: Integer :: Private
untilLock is the number of times lock has been called so far
### blocks :: Block[] :: Public
The Array of Blocks that make of the Tetromino
### r :: Rotation :: Public
The Rotation Stratagy for that Tetromino
## Methods
### drop(double v, Map\<Integer[], Block\> bs, int h) -> void :: Public
### dropHard(Map\<Integer[], Block\> bs) -> void :: Public
### move(boolean d) -> void :: Public
### rotate(boolean d) -> void :: Public
### paint(Graphics g) -> void :: Public
### lock(Map<Integer[], Block> bs) -> boolean :: Private
### init_cor() -> Map\<Character, Integer[][]\> :: Private
### init_col() -> Map\<Character, Color\> :: Private
### init_rot() -> Map\<Character, Rotate\> :: Private