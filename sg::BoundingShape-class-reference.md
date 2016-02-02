## Constructors

The constructors for BoundingShape are inherited from [sf::Transformable](http://www.sfml-dev.org/documentation/2.0/classsf_1_1Transformable.php)

## Public Member Functions

Public member functions are also inherited from [sf::Transformable](http://www.sfml-dev.org/documentation/2.0/classsf_1_1Transformable.php)

    std::vector<sf::Shape *>::size_type getNumOfShapes() const
    const sf::Shape *getShape(uint32_t) const
    std::vector<sf::Shape *>::size_type addShape(sf::Shape &)
    const sf::Shape *removeShape(uint32_t)
    void setOriginShape(uint32_t, const sf::Vector2f &)
    void setPositionShape(uint32_t, const sf::Vector2f &)
    void moveShape(uint32t, const sf::Vector2f &)
    void setRotationShape(uint32_t, float)
    void rotateShape(uint32_t, float)
    void setScaleShape(uint32_t, const sf::Vector2f &)
    void scaleShape(uint32_t, const sf::Vector2f &)
    sf::FloatRect getLocalBounds() const
    sf::FloatRect getGlobalBounds() const
    bool collides(const BoundingShape &, sf::Vector2f &, const sf::Transformable &, const sf::Transformable &) const

## Member Function Documentation

#### `std::vector<sf::Shape *>::size_type getNumOfShapes() const`
This function returns the number of shapes that are stored within the object. If no shapes are present this function will return 0. When programming with std::vector<sf::Shape *>::size_type one can treat them as integers.

#### `const sf::Shape *getShape(uint32_t idx) const`
Returns the shaped stored by the calling object at index idx. If no such shape exists NULL will be returned.

#### `std::vector<sf::Shape *>::size_type addShape(sf::Shape &newShape)`
Adds newShape to the calling object. All transformations of added shapes are now relative to the origin of calling object.

#### `const sf::Shape *removeShape(uint32_t idx)`
Removes the shape from the calling object that is located at the idx index. The removed shape is then returned. If no such index exists then NULL is returned.

#### `void setOriginShape(uint32_t idx, const sf::Vector2f &origin)`
Changes the origin of the shape at idx to the one passed in. If idx is invalid, a std::out_of_range exception will be thrown.

#### `void setPositionShape(uint32_t idx, sf::Vector2f &newPos)`
Changes the position of the shape at idx to the one passed in. If idx is invalid, a std::out_of_range exception will be thrown.

#### `void moveShape(uint32_t idx, sf::Vector2f &offset)`
Moves the position of the shape at idx by the offset passed in. If idx is invalid, a std::out_of_range exception will be thrown.

#### `void setRotationShape(uint32_t idx, float angle)`
Changes the rotation of the shape at idx to the angle passed in. If idx is invalid, a std::out_of_range exception will be thrown.

#### `void rotateShape(uint32_t idx, float angle)`
Rotates the shape at idx by the angle passed in. If idx is invalid, a std::out_of_range exception will be thrown.

#### `void setScaleShape(uint32_t idx, const sf::Vector2f &factor)`
Changes the scale of the shape at idx to the factor passed in. If idx is invalid, a std::out_of_range exception will be thrown.

#### `void scaleShape(uint32_t idx, const sf::Vector2f &factor)`
Scales the shape at idx by the factor passed in. If idx is invalid, a std::out_of_range exception will be thrown.

#### `sf::FloatRect getLocalBounds() const`
Will return the coarse grain rectangle that surrounds the entire bounding shape such that no transformations are taken into account.

#### `sf::FloatRect getGlobalBounds() const`
Will return the coarse grain rectangle that surrounds the entire bounding shape such that all shape and BoundingShape transformations are taken into account.

#### 'bool collides(const BoundingShape &bs, sf::Vector2f &least, const sf::Transformable &globalTrans1, const sf::Transformable &globalTrans2)  const'
Returns true if bs is colliding with the calling object, false otherwise. The minimum distance necessary to move the calling object such that once moved it will no longer be colliding with bs will be placed in the parameter least.