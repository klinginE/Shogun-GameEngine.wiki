GameLoop is a singleton class that keeps the game running. It manages the screen, and calls the current state's handleInput, update, and draw functions.

## Public Member Functions

| Return Type | Function Name | Function Input |
|:----------- |:------------- |:-------------- |
| GameLoop & | inst | |
| | start | |

## Member Function Documentation

#### `GameLoop & inst()`

Used to access all the other member functions. As an example: `sg::GameLoop.inst().start()`

#### `void start()`

Starts the gameloop. This function is usually called in the main() function to give control of the program over to Shogun.