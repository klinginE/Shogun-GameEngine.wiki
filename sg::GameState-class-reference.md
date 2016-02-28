The GameState represents a specific state of the game. Several ideas include a title state, a playing state, or a game over state. Within the game state are lists of game worlds, game windows, and an input manager which contain all the objects which are interacting and displaying while this game state is active.

## Constructors

    GameState()

## Public Member Functions

    virtual void render()
    virtual void update(const sf::Time &)
    void addWindow(GameWindow &)
    void addWorld(GameWorld &)
    const GameWindow * getWindow(uint32_t) const
    const GameWorld * getWorld(uint32_t) const
    const GameWindow * removeWindow(uint32_t)
    const GameWorld * removeWorld(uint32_t)
    std::size_t getNumWindows() const
    std::size_t getNumWorlds() const
    void setInputManager(const InputManager &)
    const InputManager * removeInputManager()
    const InputManager * getInputManager() const

## Constructor Documentation

#### `GameState()`

The default constructor for GameState does nothing.

## Member Function Documentation

#### `virtual void render()`

Calls the render function for each GameWindow within the game state.

#### `virtual void update(const sf::Time &tslu)`

Calls the processInput function for the InputManager within the game state, and calls the update function for each GameWorld within the game state.

#### `void addWindow(GameWindow &)`

Adds a new game window to the state to be automatically drawn.

#### `void addWorld(GameWorld &)`

Adds a new game world to the state to be automatically updated.

#### `const GameWindow * getWindow(uint32_t) const`

Returns the address of the game window at the specified index.

#### `const GameWorld * getWorld(uint32_t) const`

Returns the address of the game world at the specified index.

#### `const GameWindow * removeWindow(uint32_t)`

Removes the game window at the specified index and returns its address.

#### `const GameWindow * removeWorld(uint32_t)`

Removes the game world at the specified index and returns its address.

#### `std::size_t getNumWindows() const`

Returns the number of game windows in this game state.

#### `std::size_t getNumWorlds() const`

Returns the number of game worlds in this game state.

#### `void setInputManager(const InputManager &)`

Sets the input manager that is currently being used by this game state.

#### `const InputManager * removeinputManager()`

Removes the input manager that is currently being used by this game state and leaves the game state with no input manager. The address of the previously used input manager is returned.

#### `const InputManager * getInputManager() const`

Returns the address of the input manager which is being used by the game state.