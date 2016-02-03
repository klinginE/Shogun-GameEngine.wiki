This class publicly inherits from [sf::Transformable](http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Transformable.php)

## Constructors
    Entity()
    Entity(bool)

## Deconstructors
    ~Entity()

## Protected Member Variables
    std::vector<Component *> components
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
    void setOriginComponent(uint32_t, const sf::Vector2f &)
    void setPositionComponent(uint32_t, const sf::Vector2f &)
    void moveComponent(uint32_t, const sf::Vector2f &)
    void setRotationComponent(uint32_t, float, bool=true)
    void rotateComponent(uint32_t, float, bool=true)
    void setScaleComponent(uint32_t, const sf::Vector2f &)
    void scaleComponent(uint32_t, const sf::Vector2f &)
    sf::FloatRect getSurfaceBounds(bool=true) const
    sf::FloatRect getTextureBounds(bool=true) const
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
When inheriting the Entity class this std::vector of sg::Components will become a private member to the inherited class. These sg::Component objects are what make up the entity both graphically and in terms of shape. Components have both a sf::Drawable member and a sf::Transformable member. The sf::Drawable member is used to render to the screen while the sf::Transformable member is used internally as the shape of the entity. Often the sf::Drawable member points to the same location in memory as sf::Transformable. Therefore, when modifying one a check must be made to see if the other will also be modified. Also, the Entity deconstructor assumes that all components have been allocated using the 'new' keyword. Therefore, if any component is to added outside of Entity's code 'new' must be used. In addition, if any component were to be removed outside of Entity's code then 'delete' must also be used.

#### `std::vector<Entity *> possessions`
When inheriting the Entity class this std::vector of Entities will become a private member to the inherited class. Entities can own other Entities. When this happens the Entities being owned are stored in this possessions std::vector. No checks are done to see if the same possession is stored multiple times, but this should be avoided as unforeseen problems can be caused by doing this. When a possession is added, a check is done to see if any of the owning entity's ancestors point to the same location as the new possession; this includes the owning entity itself. If this check fails, then the new possession is not added to the owning entity and does not get pushed onto the possessions vector. In addition to this, if the new possession is already owned by an entity, then the new possession is removed from its owner and the new owner is assigned. Ownership does **not** mean that the owner is responsible for drawing, updating, or checking for collision of its possessions, the game state is still responsible for those calls. Ownership **only** implies that any transformations done to the owner, and its ancestors, are applied to its possessions. This means that if an entity is owned by another, then any transformations done to the possessions are all relative to its owner's transformations.

#### `Entity *owner`
When inheriting the Entity class this Entity pointer will become a private member to the inherited class. As explained above in possessions, Entities can own other entities. If an Entity object is owned by another this Entity pointer will point to its owner.

#### `bool isCollidable`

## Protected Member Function Documentation

#### `virtual void handleCollision(const Entity &, const std::vector<sf::Vector2f> &)`

## Public Member Function Documentation

#### `bool collides(Entity &)`


#### `bool getIsCollideable() const`


#### `void setIsCollidable(bool)`


#### `bool getDeletionStatus()`


#### `void setDeletionStatus(bool)`


#### `std::vector<Component *>::size_type getNumOfComponents() const`

#### `std::pair<const sf::Drawable *, const sf::Transformable *>getComponent(uint32_t) const`


#### `std::vector<Entity *>::size_type getNumOfPossessions() const`


#### `const Entity *getPossession(uint32_t) const`


#### `const Entity *getOwner() const`


#### `void setOriginComponent(uint32_t, const sf::Vector2f &)`


#### `void setPositionComponent(uint32_t, const sf::Vector2f &)`


#### `void moveComponent(uint32_t, const sf::Vector2f &)`


#### `void setRotationComponent(uint32_t, float, bool=true)`


#### `void rotateComponent(uint32_t, float, bool=true)`


#### `void setScaleComponent(uint32_t, const sf::Vector2f &)`


#### `void scaleComponent(uint32_t, const sf::Vector2f &)`


#### `sf::FloatRect getSurfaceBounds(bool=true) const`


#### `sf::FloatRect getTextureBounds(bool=true) const`


#### `std::vector<Component *>::size_type addDrawable(sf::Drawable &, bool=true)`


#### `std::vector<Component *>::size_type addTransformable(sf::Transformable &, bool=true)`


#### `std::vector<Component *>::size_type addComponent(sf::Drawable &, sf::Transformable &)`


#### `std::pair<sf::Drawable *, sf::Transformable *> removeComponent(uint32_t)`


#### `std::vector<Entity *>::size_type addPossession(Entity &)`


#### `Entity *removePossession(uint32_t)`


#### `int removePossession(Entity &)`


#### `virtual void update(sf::Time tslu)`


#### `virtual void draw(sf::RenderStates states=sf::RenderStates::Default)`