# Skin

The specific object Skin has the basic version and if you want something cooler you must extend!

## Decided Resolution
Play Area is 260 x 520 pixels (This is what most teams will be accessing/manipulating)

JPanel is 390 x 520 pixels

Each block is 26 x 26 pixels (4 blocks in each tetromino)

## Instance Variable
### animationFrame :: Int
This describes what frame of animation we are on

## Methods
### paint(GameState gs, Graphics g) -> void
Draws all the blocks in the stack. And draw the tetromino.

### animate(GameState gs, Graphics g) -> boolean
if the animationFrame is equal to 0(you'll have to find based on a reasonable time) then return true because were done animation.
if were not done animating we decrement the animationFrame, do some animation thing, return false

### background(GameState gs, Graphics g) -> void
Change background based on the level inside of GameState
