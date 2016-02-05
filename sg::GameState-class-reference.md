TODO: Add description here

## Constructors

    GameState()

## Public Member Functions

    virtual void render()
    virtual void update(const sf::Time &)
    std::list <GameWorld *> & accessGameWorlds()
    std::list <GameWindow *> & accessGameWindows()
    InputManager & accessInputManager()

## Constructor Documentation

#### `GameState()`

The default constructor for GameState does nothing.

## Member Function Documentation

#### `virtual void render()`

Calls the render function for each GameWindow within the game state.

#### `virtual void update(const sf::Time &)`

Calls the processInput function for the InputManager within the game state, and calls the update function for each GameWorld within the game state.

#### `std::list <GameWorld *> & accessGameWorlds()`

Returns a list of game worlds contained within the game state.

#### `std::list <GameWindow *> & accessGameWindows()`

Returns a list of game windows contained within the game state.

#### `InputManager & accessInputManager()`

Returns a reference of the input manager which is being used by the game state.