GameWorld performs collision and updating on all entities it sees. Collision is done using the "sweeping-line" approach to detect collisions in O(n) time. To be used, an object of type "GameWorld" needs to be appended to the list of gameworlds in a GameState object.

## Constructors

    GameWorld()
    GameWorld(std::vector<Entity *>)

## Public Member Functions

    virtual void update(sf::Time &)
    void addEntity(Entity &)
    const std::vector<Entity *> & getEntities() const
    void activateCollisions()
    void deactivateCollisions()
    bool getCollisionStatus() const
    void setVerticalScanline()
    void setHorizontalScanline()
    scanline_t getScanlineStatus() const

## Constructor Documentation

#### `GameWorld()`

By default, GameWorld has no InputManager, input is set to be inactive, collision is set to be active, and scan-line for collision detection is set to scan horizontally.

#### `GameWorld(std::vector<Entity *>)`

Initializes the GameWorld's list of entities. Other parameters are set the same as the default constructor.

## Member Function Documentation

#### `virtual void update(const sf::Time &)`

Handles updating of entities which exist within this world.

`update()` does 3 things by default:

* Removes entities marked for deletion
* Calls entities' update functions
* Detects collision between entities via the scan-line method. When two entities collide, their handleCollision function will be called.

#### `void addEntity(Entity &)`

Adds an entity to this world. After calling this function, the passed in entity will be displayed by all corresponding GameWindows, and will be updated automatically according to their update functions. If collision is activated, they will also collide with each-other according to their handleCollision functions.

#### `const std::vector<Entity *> & getEntities()`

Returns a vector that contains all the entities within this world. This function is used by GameWindow to determine which entities to display.

#### `void activateCollisions()`

Activates collision for this world.

#### `void deactivateCollisions()`

Deactivates collision for this world.

#### `bool getCollisionStatus() const`

Returns whether collision is activated for this world.

#### `void setVerticalScanline()`

Sets the scan-line used for detecting collision within this world to vertical mode. A vertical scan-line is useful for games where entities are spread out in the vertical direction.

#### `void setHorizontalScanline()`

Sets the scan-line used for detecting collision within this world to horizontal mode. A horizontal scan-line is useful for games where entities are spread out in the horizontal direction.

#### `scanline_t getScanlineStatus() const`

Returns whether the scan-line used for detecting collision within this world is set to the horizontal or vertical configuration.

Returns `sg::scanline_t::VERTICAL` if scan-line is in the vertical configuration.

Returns `sg::scanline_t::HORIZONTAL` if scan-line is in the horizontal configuration.