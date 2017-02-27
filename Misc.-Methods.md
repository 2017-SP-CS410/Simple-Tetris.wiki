# Misc. Methods
##Instance Variables needed
### score :: Integer :: Private
Score of the game
### level :: Int :: Private
Current level the game is on
### current_Tet :: Tetromino :: Private
The Tetromino that is currently falling
### gravity :: Double :: Private
This is the variable that is given to current_Tet when drop is called on it    
Max is 20
### deleteLines(Block[] bs) -> void :: Public
bs are the Blocks that just got locked into by a shape    
Check if any of the locked in blocks are over the well   
If any of them do then call gameOver(False)
Check if any of the provided blocks cause there to be a whole line   
If a line of Blocks is found remove them from the stack and call updateScore with the number of lines cleared
Finally call nextTetromino
### nextTetromino(boolean cleared) -> void :: Public
cleared tells nextTetromino if a line was cleared
Replaces the current_Tet with a new semi randomly picked Tetromino   
The way a Tetromino is going to be picked is by using the concept of a bag with all the Tetrominos in it.   
A Tetromino is randomly pulled out of the bag and that becomes the next Tetromino and it is not put back into the bag.
Once the bag is empty all the Tetrominos get put back in.    
nextTetromino also increase the level by 1, but will stop increasing at 99, 199, 299, 399, etc. until a line is cleared.
Once 999 is cleared call gameOver with win
Also increase the gravity by .02 the Max Gravity for each level block

|0-99|100-199|200-299|300-399|400-499|500-599|600-699|700-799|800-899|900-999|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|2|4|6|8|10|12|14|16|18|20|
### updateScore(Integer lines) -> void :: Public
Simply updates the score value based on the number of lines cleared    

| One | Two | Three | Four(Tetris) |    
| :---: | :---: | :---: | :---: |    
| 40*(level+1) | 100*(level+1) | 300*(level+1) | 1200*(level+1) |

### gameOver(boolean win) -> void :: Public
Plays a gameOver sequence where the Boolean determines if its because the game was won or lost   