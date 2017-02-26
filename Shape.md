# Shape
## Constructor(Character c)
The Character c given to the constructor can be one of 7 possiblities ["I","J","L","O","S","T","Z"] for the 7 Tetrominos. <br />
It is then used to get the X,Y pair and Color out of SHAPE_COORDINATES and SHAPE_COLORS respectively to create the blocks of that shape. <br />
Addionaly the Character c is used to grap the proper Rotation Stratagie out of SHAPE_ROTATIONS for r.
## Instance Variables
### SHAPE_COORDINATES :: Map<Character, Integer[]> :: Private
### SHAPE_COLORS :: Map<Character, Color> :: Private
### SHAPE_ROTATIONS :: Map<Character, Rotate> :: Private
### LOCK_TIME :: Integer :: Private
### untilLock :: Integer :: Private
### blocks :: Block[] :: Public
### r :: Rotation :: Public
## Methods