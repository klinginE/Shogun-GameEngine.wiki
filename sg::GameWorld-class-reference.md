GameWorld performs collision and updating on all entities it sees.

Collision is done using the "sweeping-line" approach to detect collisions in O(n) time.

To be used, an object of type "GameWorld" needs to be appended to the list of gameworlds in a GameState object.

## Constructors

| Constructor Input |
|:----------------- |
| InputManager * |
| std::vector<Entity *> entities |
| InputManager *inputManager, std::vector<Entity *> entities |

## Public Member Functions

| Return Type | Function Name | Function Input |
|:----------- |:------------- |:-------------- |
| | update | sf::Time |
| | addEntity | Entity * |
| | removeEntity | Entity * |
| const std::vector<Entity *> | getEntities | |
| | activateCollisions | |
| | deactivateCollisions | |
| bool | getCollisionStatus | |
| | activateInput | |
| | deactivateInput | |
| bool | getInputStatus | |
| | setVerticalScanline | |
| | setHorizontalScanline | |
| sg::scanline_t | getScanlineStatus | |
| | setInputManager | InputManager * |

## Member Function Documentation

#### `void registerEntity(Entity *entity)`

Registers the entity to be used in collision detection. Make sure to register new entities as they are created.

#### `void unregisterEntity(Entity *entity)`

Unregisters an entity from being used in collision detection. Make sure to un-register entities that are not used anymore.

#### `bool isEntityRegistered(Entity *entity)`

Checks if an entity has been registered.

#### `int numEntitiesRegistered(Entity *entity)`

Returns the number of entities that are currently registered.

#### `void detectCollisions()`

Detects collisions between entities, calls the entities' `collision()` function for entities which have collided.