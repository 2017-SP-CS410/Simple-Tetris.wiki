# Depricated
# Misc. Methods
##Instance Variables
### score :: Integer
Score of the game
### level :: Int
Current level the game is on
### current_Tet :: Tetromino
The Tetromino that is currently falling
### gravity :: Double
This is the variable that is given to current_Tet when drop is called on it    
Max is 20
### animationState :: Boolean
Is animation currently going on?
## Methods
### deleteLines() -> void :: Public
This gets called whenever a Tetromino get locked in   
   
Check if there are any not nulls in stack[0] or stack[1]. If there is call game over because a Tetronimo has locked off screen.   
   
Check if any lines have been cleared   
If some have tell score to update with the number of cleared lines   
change animation state   
   
Increase the level up to 99, 199, 299, ... Once those levels are reached 1 line must be cleared for the level to advance.   
If level 999 was cleared call gameOver(True)
Increase the gravity by .02 the Max Gravity for each level block

|0-99|100-199|200-299|300-399|400-499|500-599|600-699|700-799|800-899|900-999|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|2|4|6|8|10|12|14|16|18|20|

call nextTetromino
### nextTetromino() -> void :: Public
Randomly picks the next Tetronimo
### updateScore(Integer lines) -> void :: Public
Simply updates the score value based on the number of lines cleared    

| One | Two | Three | Four(Tetris) |    
| :---: | :---: | :---: | :---: |    
| 40*(level+1) | 100*(level+1) | 300*(level+1) | 1200*(level+1) |

### gameOver(boolean win) -> void :: Public
Plays a gameOver sequence where the Boolean determines if its because the game was won or lost   