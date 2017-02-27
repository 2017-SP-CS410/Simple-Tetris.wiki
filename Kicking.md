# Kicking
This project is going to use a simplified version of the SRS kicking.   
There are two tables that are needed as reference.   
#### Clockwise Table
| | |
| :---: | :---: |
| 2 | |
| 1 | * |
| | 3 |
| | 4 |
#### CounterClockwise Table
| | |
| :---: | :---: |
| | 2 |
| * | 1 |
| 3 | |
| 4 | |
For both of these Tables the * is the place where the Tetromino currently is coordinates of the Table represent how the Tetromino should be shifted and the numbers represent the order they should be checked.   
    
For example if we rotated a Tetromino Clockwise and it was a valid rotation the kick method would follow these steps    
1. Shift the Original Rotated Tetromino one space to the left    
2. Check if this is a valid spot    
3. Shift the Original Rotated Tetromino one space to the left and one space up   
4. Check if this is a valid spot   
5. Shift the Original Rotated Tetromino one space down   
6. Check if this is a valid spot    
7. Shift the Original Rotated Tetromino two spaces down    
8. Check if this is a valid spot    