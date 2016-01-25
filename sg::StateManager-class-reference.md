StateManager is a singleton class that manages a stack of all the game states.

## Constructors

As a singleton, StateManager has no constructors.

## Public Member Functions

    StateManager & inst()
    void pushState(GameState *state)
    GameState * popState()
    GameState * peekState()

## Member Function Documentation

#### `StateManager & inst()`

Used to access all the other member functions. As an example, to pop a state, the function call looks like: `sg::StateManager.inst().popState()`

#### `void pushState(GameState *state)`

Adds a game-state to the top of the stack.

#### `GameState * popState()`

Removes the game-state from the top of the stack, and returns a pointer to this game state.

Returns a NULL pointer if the stack is currently empty.

#### `GameState * peekState()`

Returns a pointer to the current state the game is in. This function is called by sg::GameLoop to make sure the game is always running in its current state.