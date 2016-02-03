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
Public member functions are also inherited from [sf::Transformable](http://www.sfml-dev.org/documentation/2.3.2/classsf_1_1Transformable.php)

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
    int removePossession(Entity *)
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
When inheriting the Entity class this std::vector of sg::Components will become private to the inherited class. These sg::Component objects are what make up the entity both graphically and in terms of shape. Components have both a sf::Drawable member and a sf::Transformable member. The sf::Drawable member is used to render to the screen while the sf::Transformable member is used internally as the shape of the entity. Often the sf::Drawable member points to the same location in memory as sf::Transformable. Therefore, when modifying one a check must be made to see if the other will also be modified. Also, the Entity deconstructor assumes that all components have been allocated using the 'new' keyword. Therefore, if any component is to added outside of the base classes code 'new' must be used. In addition, if any component were to be removed outside of the base classes code then 'delete' must also be used.

#### `std::vector<Entity *> possessions`


#### `Entity *owner`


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


#### `int removePossession(Entity *)`


#### `virtual void update(sf::Time tslu)`


#### `virtual void draw(sf::RenderStates states=sf::RenderStates::Default)`