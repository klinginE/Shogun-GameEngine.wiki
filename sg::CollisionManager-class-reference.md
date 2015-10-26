CollisionManager is a class that manages collision within its game-state. It uses the "sweeping-line" approach to detect collisions in O(n) time. The entities are sorted by position using "insertion-sort", which sorts very efficiently for mostly-sorted lists. An object of this class is instantiated in the initialization of the game-state, and then is used in the update function in the game-state.

## Public Member Functions

| Return Type | Function Name | Function Input |
|:----------- |:------------- |:-------------- |
| | registerEntity | Entity * |
| | unregisterEntity | Entity * |
| bool | isEntityRegistered | Entity * |
| int | numEntitysRegistered | |
| | detectCollisions | |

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