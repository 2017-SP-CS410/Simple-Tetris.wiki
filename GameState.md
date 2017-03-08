# GameState
## Instance Variables 
### Block[][] stack 
This is the pile in the well
### Tetronimo currentTet
This current falling Tetronimo
### Integer score
This the score
### Double gravity 
This is how fast Tetrominos falls
### State state 
This is an enumerated type to describe the states

### Integer untilLock
The amount of time that has passed since we got a lock signal

### int[4] deletedLines 
These are the blocks that animateLineDel will act on

### [[/GamePlay]] gp 
This has all the Game Play methods
### [[/Skin]] s
This has all the graphics methods

## Methods 
### tick 
Check what state we are currently in:
if were falling then call drop.   
if were locking, then check to see if !untilLock = 0. Then decrement it by one.   
else if untilLock = 0 call lock and call deleteLine and if deleteLine = true then change state to animation.   
If deleteLine returns false then return to falling state and generate new tetromino.

### drop() -> void
We delegate to the tetronimo drop. And if it returns true then change state into locking.

### lock() -> void
Make all the blocks that are apart of the Tetromino and add them to the stack in their proper grid coordinant.

### deleteLines() -> boolean
Find all the places where there is a full line    
add those lines that are being deleted to the deletedLines variable.   
return true if lines do need to be deleted otherwise returned false.

### updateScore(Integer lines) -> void 
Updates score based on lines

### horizontalMove(Boolean direction) -> void 
Delegates to the tetromino horizontalMove

### rotate(Boolean direction) -> void 
Delegates to the tetromino rotate.

### paint(Graphics g) 
Delegate to S (Skin object) paint.   
If the state is animation tell the skin to animate    
If animate returns true set game state back to falling.   
Move everything that was dictated by deletion down to their appropriate spots.   
Then generate a new tetromino.   
