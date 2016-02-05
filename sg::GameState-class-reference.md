The GameState represents a specific state of the game. Several ideas include a title state, a playing state, or a game over state. Within the game state are lists of game worlds, game windows, and an input manager which contain all the objects which are interacting and displaying while this game state is active.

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