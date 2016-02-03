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
    std::vector<Component *>::size_type getNumOfComponents() const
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
    std::vector<Component *>::size_type addDrawable(sf::Drawable &, bool=true)
    std::vector<Component *>::size_type addTransformable(sf::Transformable &, bool=true)
    std::vector<Component *>::size_type addComponent(sf::Drawable &, sf::Transformable &)
    std::pair<sf::Drawable *, sf::Transformable *> removeComponent(uint32_t)
    std::vector<Entity *>::size_type addPossession(Entity &)
    Entity *removePossession(uint32_t)
    int removePossession(Entity *)
    virtual void update(sf::Time tslu)
    virtual void draw(sf::RenderStates states=sf::RenderStates::Default)

## Constructor Documentation

####`Entity()`


####`Entity(bool)`


## Deconstructor Documentation

####`~Entity()`


## Protected Member Variable Documentation

#### `std::vector<Component *> components`


#### `std::vector<Entity *> possessions`


#### `Entity *owner`


#### `bool isCollidable`

## Protected Member Function Documentation

###### `virtual void handleCollision(const Entity &, const std::vector<sf::Vector2f> &)`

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