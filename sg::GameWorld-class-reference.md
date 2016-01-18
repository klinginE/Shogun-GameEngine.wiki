GameWorld performs collision and updating on all entities it sees.

Collision is done using the "sweeping-line" approach to detect collisions in O(n) time.

To be used, an object of type "GameWorld" needs to be appended to the list of gameworlds in a GameState object.

## Constructors

    GameWorld()
    GameWorld(InputManager *)
    GameWorld(std::vector<Entity *>)
    GameWorld(InputManager *, std::vector<Entity *>)

## Public Member Functions

    virtual void update(sf::Time &)
    void addEntity(Entity *)
    const std::vector<Entity *> & getEntities()
    void activateCollisions()
    void deactivateCollisions()
    bool getCollisionStatus()
    void activateInput()
    void deactivateInput()
    bool getInputStatus()
    void setVerticalScanline()
    void setHorizontalScanline()
    scanline_t getScanlineStatus()
    void setInputManager(sg::InputManager *)

## Constructor Documentation

#### `GameWorld()`

TODO: Add description here

#### `GameWorld(InputManager *)`

TODO: Add description here

#### `GameWorld(std::vector<Entity *>)`

TODO: Add description here

#### `GameWorld(InputManager *, std::vector<Entity *>)`

TODO: Add description here

## Member Function Documentation

#### `virtual void update(sf::Time &)`

TODO: Add description here

#### `void addEntity(Entity *)`

TODO: Add description here

#### `const std::vector<Entity *> & getEntities()`

TODO: Add description here

#### `void activateCollisions()`

TODO: Add description here

#### `void deactivateCollisions()`

TODO: Add description here

#### `bool getCollisionStatus()`

TODO: Add description here

#### `void activateInput()`

TODO: Add description here

#### `void deactivateInput()`

TODO: Add description here

#### `bool getInputStatus()`

TODO: Add description here

#### `void setVerticalScanline()`

TODO: Add description here

#### `void setHorizontalScanline()`

TODO: Add description here

#### `scanline_t getScanlineStatus()`

TODO: Add description here

#### `void setInputManager(sg::InputManager *)`

TODO: Add description here
