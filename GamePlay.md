This class specifies how certain aspects of the game works that can possibly be changed.   
Think of this class as describing the methods that change when you change game modes.  
The class its self contains a basic version of the game play elements.

# Methods
### update(GameState, Integer) -> void
##### General
Updates the level, score, and gravity inside of the GameState based on the Integer provided.
##### Basic
If the Integer is greater than 0 then the following happens.   
Level is incremented by 1
Gravity is Increased by 2%
Score is incremented by the Integer

### nextTet(GameState) -> void 
##### General
This is an abstract factory for creating a Tetromino and replacing the currentTet inside of the GameState.
##### Basic
Randomly Selects a new Tetromino and places it at the position (130, -52), which is in the middle and just off the screen.
