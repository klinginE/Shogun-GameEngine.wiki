GameWorld performs collision and updating on all entities it sees.

Collision is done using the "sweeping-line" approach to detect collisions in O(n) time.

To be used, an object of type "GameWorld" needs to be appended to the list of gameworlds in a GameState object.

## Constructors

    [GameWorld()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#gameworld)
    [GameWorld(InputManager *)](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#gameworldinputmanager-)
    [GameWorld(std::vector<Entity *>)](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#gameworldstdvectorentity-)
    [GameWorld(InputManager *, std::vector<Entity *>)](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#gameworldinputmanager--stdvectorentity-)

## Public Member Functions

    [virtual void update(sf::Time &)](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#virtual-void-updatesftime-)
    [void addEntity(Entity *)](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-addentityentity-)
    [const std::vector<Entity *> & getEntities()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#const-stdvectorentity---getentities)
    [void activateCollisions()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-activatecollisions)
    [void deactivateCollisions()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-deactivatecollisions)
    [bool getCollisionStatus()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#bool-getcollisionstatus)
    [void activateInput()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-activateinput)
    [void deactivateInput()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-deactivateinput)
    [bool getInputStatus()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#bool-getinputstatus)
    [void setVerticalScanline()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-setverticalscanline)
    [void setHorizontalScanline()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-sethorizontalscanline)
    [scanline_t getScanlineStatus()](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#scanline_t-getscanlinestatus)
    [void setInputManager(sg::InputManager *)](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference#void-setinputmanagersginputmanager-)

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
