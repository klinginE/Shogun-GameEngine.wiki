This class publicly inherits from [sf::Transformable](http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Transformable.php)

## Constructors
    Entity()
    Entity(bool)

## Deconstructors
    ~Entity()

## Protected Member Variables
    std::vector<sg::Component *> components
    std::vector<Entity *> possessions
    Entity *owner
    bool isCollidable

## Protected Member Functions
    virtual void handleCollision(const Entity &, const std::vector<sf::Vector2f> &)

## Public Member Functions
    bool collides(Entity &)
    bool getIsCollideable() const
    void setIsCollidable(bool)
    bool getDeletionStatus()
    void setDeletionStatus(bool)
    std::vector<sg::Component *>::size_type getNumOfComponents() const
    std::pair<const sf::Drawable *, const sf::Transformable *>getComponent(uint32_t) const
    std::vector<Entity *>::size_type getNumOfPossessions() const
    const Entity *getPossession(uint32_t) const
    const Entity *getOwner() const
    std::pair<sf::Vector2f, float> getGlobalTransform(sf::Transform &) const
    sf::Vector2f getGlobalPosition() const
    float getGlobalRotation() const
    sf::Vector2f getGlobalScale() const
    void setGlobalPosition(float, float)
    void setGlobalPosition(const sf::Vector2f &)
    void moveGlobally(float, float)
    void moveGlobally(const sf::Vector2f &)
    void setGlobalRotation(float, bool=true)
    void rotateGlobally(float, bool=true)
    void setGlobalScale(float, float)
    void setGlobalScale(const sf::Vector2f &)
    void scaleGlobally(float, float)
    void scaleGlobally(const sf::Vector2f &)
    void setOriginComponent(uint32_t, const sf::Vector2f &)
    void setPositionComponent(uint32_t, const sf::Vector2f &)
    void moveComponent(uint32_t, const sf::Vector2f &)
    void setRotationComponent(uint32_t, float, bool=true)
    void rotateComponent(uint32_t, float, bool=true)
    void setScaleComponent(uint32_t, const sf::Vector2f &)
    void scaleComponent(uint32_t, const sf::Vector2f &)
    sf::FloatRect getSurfaceBounds(bool=true) const
    sf::FloatRect getTextureBounds(bool=true) const
    bool isPointInSurfaceBounds(sf::Vector2f &, bool) const
    bool isPointInTextureBounds(sf::Vector2f &, bool) const
    std::vector<sg::Component *>::size_type addDrawable(sf::Drawable &, bool=true)
    std::vector<sg::Component *>::size_type addTransformable(sf::Transformable &, bool=true)
    std::vector<sg::Component *>::size_type addComponent(sf::Drawable &, sf::Transformable &)
    std::pair<sf::Drawable *, sf::Transformable *> removeComponent(uint32_t)
    std::vector<Entity *>::size_type addPossession(Entity &)
    Entity *removePossession(uint32_t)
    int removePossession(Entity &)
    virtual void update(sf::Time tslu)
    virtual void draw(sf::RenderStates states=sf::RenderStates::Default)

## Constructor Documentation

####`Entity()`
Basic constructor. Makes entity collidable and without an owner.

####`Entity(bool setCollidable)`
Same as basic constructor but also sets weather or not the entity is collidable by the passed in bool.

## Deconstructor Documentation

####`~Entity()`
Basic deconstructor. Automatically gets called when the object loses scope. Deletes all internal components.

## Protected Member Variable Documentation

#### `std::vector<sg::Component *> components`
When inheriting the Entity class this std::vector of sg::Components will become a private member to the inherited class. These sg::Component objects are what make up the entity both graphically and in terms of shape. sg::Components have both a sf::Drawable member and a sf::Transformable member. The sf::Drawable member is used to render to the screen while the sf::Transformable member is used internally as the shape of the entity. Often the sf::Drawable member points to the same location in memory as sf::Transformable. Therefore, when modifying one a check must be made to see if the other will also be modified. Also, the Entity deconstructor assumes that all components have been allocated using the 'new' keyword. Therefore, if any component is to added outside of Entity's code 'new' must be used. In addition, if any component were to be removed outside of Entity's code then 'delete' must also be used.

#### `std::vector<Entity *> possessions`
When inheriting the Entity class this std::vector of Entities will become a private member to the inherited class. Entities can own other Entities. When this happens the Entities being owned are stored in this possessions std::vector. No checks are done to see if the same possession is stored multiple times, but this should be avoided as unforeseen problems can be caused by doing this. When a possession is added, a check is done to see if any of the owning entity's ancestors point to the same location as the new possession; this includes the owning entity itself. If this check fails, then the new possession is not added to the owning entity and does not get pushed onto the possessions vector. In addition to this, if the new possession is already owned by an entity, then the new possession is removed from its owner and the new owner is assigned. Ownership does **not** mean that the owner is responsible for drawing, updating, or checking for collision of its possessions, the game state is still responsible for those calls. Ownership **only** implies that any transformations done to the owner, and its ancestors, are applied to its possessions. This means that if an entity is owned by another, then any transformations done to the possessions are all relative to its owner's transformations.

#### `Entity *owner`
When inheriting the Entity class this Entity pointer will become a private member to the inherited class. As explained above in possessions, Entities can own other entities. If an Entity object is owned by another this Entity pointer will point to its owner.

#### `bool isCollidable`
When inheriting the Entity class this bool will become a private member to the inherited class. If isCollidable is true, then collision is done between this entity and other entities. Otherwise no collision is done.

## Protected Member Function Documentation

#### `virtual void handleCollision(const Entity &e, const std::vector<sf::Vector2f> &collisionVectors)`
When inheriting the Entity class this method will become a private member to the inherited class. Handle collision is called every time an entity collides with another. The entity that it collides with is passed in a the parameter e. The parameter collisionVectors is used to understand how the calling entity is colliding with e. In theory, if each component of the calling entity were to be moved by the vectors in collisonVectors, then the entities would no longer be colliding. This function is automatically called by the calling entity's collides function.

## Public Member Function Documentation

#### `bool collides(Entity &e)`
Check to see if the calling entity is colliding with e. This function is automatically called by GameState during its update loop for all entities stored in the same state. If the calling entity is colliding with the e, then this function will automatically call handleCollision() on both the calling enity and e.

#### `bool getIsCollideable() const`
Returns true if isCollidable has been set to true, otherwise false.

#### `void setIsCollidable(bool flag)`
Sets the value of isCollidable to the passed in flag.

#### `bool getDeletionStatus()`
Returns true if the calling entity has been marked for deletion, otherwise false.

#### `void setDeletionStatus(bool newDeletionStatus)`
Set the delete status of the calling entity to the passed in newDeletionStatus.

#### `std::vector<sg::Component *>::size_type getNumOfComponents() const`
Returns the number of components that the entity has. std::vector<sg::Component>::size_type can be treated like an int.

#### `std::pair<const sf::Drawable *, const sf::Transformable *> getComponent(uint32_t idx) const`
Returns the sf::Drawable and sf::Transformable that makes up the component at position idx. If there is no component at idx, then a pair of NULLs is returned. **Be carefull!** Often times the sf::Drawable and sf::Transformable point to the same location in memory. Make sure to check this before manipulating that memory location.

#### `std::vector<Entity *>::size_type getNumOfPossessions() const`
Returns the number of possessions the entity has. std::vector<Entity *>::size_type can be treated like an int.

#### `const Entity *getPossession(uint32_t idx) const`
Returns the entity stored at idx in the calling entity's possessions vector. If there is no such index then NULL is returned.

#### `const Entity *getOwner() const`
Returns the owner of the calling entity. If there is no owner then NULL is returned.

#### `std::pair<sf::Vector2f, float> getGlobalTransform(sf::Transform &globalTransform) const`
Changes the passed in sf::Transform such it reflects the total transformations done to the calling entity and its ancestors. As a bonus this function will return a pair where the first element of the pair is the global scale of the entity and the second is the global rotation of this entity.

#### `sf::Vector2f getGlobalPosition() const`
Returns the total position in the world with taking the global transformation into account.

#### `float getGlobalRotation() const`
Returns the total rotation in the world with taking the global transformation into account.

#### `sf::Vector2f getGlobalScale() const`
Returns the total scale of the in the world with taking the global transform into account.

#### `void setGlobalPosition(float x, float y)`
Sets the calling entity's global world coordinates to x, y.

#### `void setGlobalPosition(const sf::Vector2f &position)`
Sets the calling entity's global world coordinates to the passed in sf::Vector2f.

#### `void moveGlobally(float x, float y)`
Move the calling entity by x and y in the global coordinate system.

#### `void moveGlobally(const sf::Vector2f &offset)`
Move the calling entity by offset in the global coordinate system.

#### `void setGlobalRotation(float angle, bool useDeg=true)`
Sets the calling entity's rotation to angle. If useDeg is true then the angle is assumed to be in degrees. Otherwise, the angle is assumed to be in radians.

#### `void rotateGlobally(float angle, bool useDeg=true)`
Rotates the calling entity by angle. If useDeg is true then the angle is assumed to be in degrees. Otherwise, the angle is assumed to be in radians. This function is redundant as it just calls rotate(angle).

#### `void setGlobalScale(float factorX, float factorY)`
Sets the calling entity's scale to factorX, factorY.

#### `void setGlobalScale(const sf::Vector2f &factor)`
Sets the calling entity's scale to factor.

#### `void scaleGlobally(float factorX, float factorY)`
Scales the calling entity's scale by factorX, factorY. This function is redundant as it just calls scale(factorX, factorY).

#### `void scaleGlobally(const sf::Vector2f &factor)`
Scales the calling entity's scale by factor. This function is redundant as it just calls scale(factor).

#### `void setOriginComponent(uint32_t idx, const sf::Vector2f &origin)`
Sets the origin of the component located at idx to the passed in sf::Vector2f. The new origin is always relative to the calling entity's origin. If idx is not a valid index then nothing happens.

#### `void setPositionComponent(uint32_t idx, const sf::Vector2f &position)`
Sets the position of the component located at idx to the passed in sf::Vector2f. The new position is always relative to the calling entity's position. If idx is not a valid index then nothing happens.

#### `void moveComponent(uint32_t idx, const sf::Vector2f &offset)`
Moves the position of the component located at idx by the passed in sf::Vector2f. The new position is always relative to the calling entity's position. If idx is not a valid index then nothing happens.

#### `void setRotationComponent(uint32_t idx, float angle, bool useDeg=true)`
Sets the rotation of the component located at idx to the passed in float. If useDeg is true, then the angle is assumed to be in degrees, otherwise the angle is assumed to be in radians. The new rotation is always relative to the calling entity's rotation. If idx is not a valid index then nothing happens.

#### `void rotateComponent(uint32_t idx, float angle, bool useDeg=true)`
Rotates the component located at idx by the passed in float. If useDeg is true, then the angle is assumed to be in degrees, otherwise the angle is assumed to be in radians. The new rotation is always relative to the calling entity's rotation. If idx is not a valid index then nothing happens.

#### `void setScaleComponent(uint32_t idx, const sf::Vector2f &factor)`
Sets the scale of the component located at idx to the passed in sf::Vector2f. The new scale is always relative to the calling entity's scale. If idx is not a valid index then nothing happens.

#### `void scaleComponent(uint32_t idx, const sf::Vector2f &factor)`
Scales the component located at idx by the passed in sf::Vector2f. The new scale is always relative to the calling entity's scale. If idx is not a valid index then nothing happens.

#### `sf::FloatRect getSurfaceBounds(bool useGlobal=true) const`
Returns a rectangle that encapsulates the sf::Transformables of the calling Entity's components. If useGlobal is true, then all transformations will be applied when calculating the bounds, otherwise, no transformations are applied during the calculations resulting in the local bounds being returned.

#### `sf::FloatRect getTextureBounds(bool useGlobal=true) const`
Returns a rectangle that encapsulates the sf::Drawables of the calling Entity's components. If useGlobal is true, then all transformations will be applied when calculating the bounds, otherwise, no transformations are applied during the calculations resulting in the local bounds being returned.

#### `bool isPointInSurfaceBounds(sf::Vector2f &, bool) const`
Returns true if the provided vector lies within the calling entity's surface bounds, otherwise returns false.

#### `bool isPointInTextureBounds(sf::Vector2f &, bool) const`
Returns true if the provided vector lies within the calling entity's texture bounds, otherwise returns false.

#### `std::vector<sg::Component *>::size_type addDrawable(sf::Drawable &newDrawable, bool makeTransformable=true)`
Adds a component to the calling entity with the passed in sf::Drawable. If makeTransformable is true and newDrawable can be cast into a sf::Transformable, then newDrawable will also be used as the transformable for the new component, otherwise, newDrawable is only added as a sf::Drawable. This function will return the index in which the sf::Drawable is added. std::vector<sg::Component *>::size_type can be treated like int. If newDrawable is used as a sf::Transformable and it is a sg::Entity then this function will throw an invalid_argument exception.

#### `std::vector<sg::Component *>::size_type addTransformable(sf::Transformable &newTransformable, bool makeDrawable=true)`
Adds a component to the calling entity with the passed in sf::Transformable. If makeDrawable is true and newTransformable can be cast into a sf::Drawable, then newTransformable will also be used as the sf::Drawable for the new component, otherwise, newTransformable is only added as a sf::Transformable. This function will return the index in which the sf::Transformable is added. std::vector<sg::Component *>::size_type can be treated like int. If newTransformable is a sg::Entity then this function will throw an invalid_argument exception.

#### `std::vector<sg::Component *>::size_type addComponent(sf::Drawable &newDrawable, sf::Transformable &newTransformable)`
Adds a component to the calling entity with the passed in sf::Drawable and sf::Transformable. This function will return the index in which the sf::Transformable is added. std::vector<sg::Component *>::size_type can be treated like int. If newTransformable is a sg::Entity then this function will throw an invalid_argument exception.

#### `std::pair<sf::Drawable *, sf::Transformable *> removeComponent(uint32_t idx)`
Removes the component from entity at the given idx. The removed sf::Drawable and sf::Transformable are returned as a pair. **Be carefull!** Often the sf::Drawable and sf::Transformable point to the same location in memory. Make sure to check this before manipulate that memory location. If idx is not a valid index then both parts of the pair will be NULL.

#### `std::vector<Entity *>::size_type addPossession(Entity &newPossession, bool adjustForRelativeChange=true)`
Adds an entity as a new possession to the calling entity. If newPossession points to the same location as the calling Entity or any of its ancestors, then the newPossession will not be added. If the newPossession already owned by another then newPossession will not be added. This function will return the index that newPossession was added to. std::vector<Entity *>::size_type can be treated like an int. If adjustForRelativeChange is true then newPossession's initial global transformations will be kept the same as its current local transformation. This does not prevent the owner from changing newPossession's transform. Otherwise, The current local transform will now be used relative to the new owner.

#### `Entity *removePossession(uint32_t idx, bool adjustForRelativeChange=true)`
Removes the possession of the entity at the location of idx. The removed possession will be returned by this method. If idx is not a valid index then NULL will be returned. If adjustForRelativeChange is true, then the global transform applied to the removed Entity by its ancestors will now be applied to the removed Entity. Otherwise, the removed entity's local transform will become its global transform.

#### `int removePossession(Entity &removePossession, bool adjustForRelativeChange=true)`
Removes the possession of the entity that points to the same location as removePossession. The index of the removed possession will be returned by this method. If removePossession is not one of the calling entity's possessions then -1 will be returned. If adjustForRelativeChange is true, then the global transform applied to the removed Entity by its ancestors will now be applied to the removed Entity. Otherwise, the removed entity's local transform will become its global transform.

#### `virtual void update(sf::Time tslu)`
Updates the calling entity by the amount of time passed in. When inheriting from Entity overwrite this function to handle how your inherited class handles the update portion of the game loop. It is highly recommended that if this function is overwritten in an inherited class that Entity::update(tslu) is still called because it handles the updating of all components correctly for you.

#### `virtual void draw(sf::RenderStates states=sf::RenderStates::Default)`
Draw the calling entity to the screen under the passed in states. When inheriting from Entity overwrite this function to handle how your inherited class draws itself to the screen. It is highly recommended that if this function is overwritten in an inherited class that Entity::draw(states) is still called because it handles the drawing of all components correctly for you.