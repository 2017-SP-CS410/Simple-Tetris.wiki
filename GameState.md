This class contains all of the variables related to the game and all of the methods needed to make it run.   
The only methods that should be called from the main program should be the tick, paint, and the methods responsible for movement.

# Instance Variables 
### Block[][] stack 
These are all of the Blocks that are currently locked in and are apart of the game.

### Tetronimo currentTet
This is the current Tetromino that is falling on the screen.

### Integer score
This the score

### Double gravity 
This is how many pixels the current Tetromino falls every time drop is called.

### State state 
This is an enumerated type to describe the states.   

| State | Description |
| :---: | :---------: |
| falling | In this state when a Tetromino is falling |
| locking | In this state when a Tetromino is locking in place |
| animation | In this state when lines are being deleted through an animation |
| paused | In this state when the game is paused |

### Integer untilLock
The amount of time that needs to pass during the locking state for the current Tetromino to lock in.

### int[4] deletedLines 
These are the indices of rows inside of the stack that need to be animated and removed

### [[GamePlay]] gp :: Constructor
This has all of the methods for a specific mode of the game.

### [[Skin]] s :: Constructor
This contains all of the graphical methods such has paint and animate.

# Methods 
### tick 
Drops or locks the current Tetromino based on the current state and the instance variables.   
If the state is falling than the only thing that is called is drop.   
If the state is locking then either untilLock is 0 in which case we need to lock and try to delete lines, or untilLock isn't 0 then we need to decorate it.
If we are not in either of those two states then nothing happens.

### drop() -> void
Simply tell the Tetromino to drop and if that returns true set the state to locking.

### lock() -> void
Decompose the current Tetromino into a set of Blocks and add them into the stack based on their x and y positions.

### deleteLines() -> boolean
Find all the rows that are full of Blocks
add row indices to the deletedLines variable.   
return true if lines do need to be deleted otherwise returned false.

### update(Integer) -> void 
Delegates to the GameState update

### horizontalMove(Boolean) -> void 
The Boolean discribes the direction, True: Right, False: Left   
Delegates to the tetromino horizontalMove

### rotate(Boolean) -> void
The Boolean discribes the direction, True: cw, False, ccw   
Delegates to the tetromino rotate.

### paint(Graphics) -> void
Delegate to Skin.paint   
If the state is animation then delegate to Skin.animate
If animate returns true set game state back to falling.   
And move all of the Blocks that are above the deletedLines down by 1.   
Then generate a new Tetromino by delegating to the GameState.nextTet   
