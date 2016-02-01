TODO: Add description here

## Constructors

The constructors for BoundingShape are inherited from [sf::Transformable](http://www.sfml-dev.org/documentation/2.0/classsf_1_1Transformable.php)

## Public Member Functions

Public member functions are also inherited from [sf::Transformable](http://www.sfml-dev.org/documentation/2.0/classsf_1_1Transformable.php)

    std::vector<sf::Shape *>::size_type getNumOfShapes() const
    const sf::Shape *getShape(uint32_t) const
    std::vector<sf::Shape *>::size_type addShape(sf::Shape &)
    const sf::Shape *removeShape(uint32_t)
    void setOrigin(float, float)
    void setOrigin(const sf::Vector2f &)
    void setPosition(float, float)
    void setPosition(const sf::Vector2f &)
    void move(float, float)
    void move(const sf::Vector2f &)
    void setRotation(float)
    void rotate(float)
    void setScale(const sf::Vector2f &)
    void setScale(float, float)
    void scale(const sf::Vector2f &)
    void scale(float, float)
    sf::FloatRect getLocalBounds() const
    sf::FloatRect getGlobalBounds() const
    bool collides(const BoundingShape &, sf::Vector2f &, const sf::Transformable &, const sf::Transformable &) const

## Member Function Documentation

#### `std::vector<sf::Shape *>::size_type getNumOfShapes() const`
This function returns the number of shapes that are stored within the object. If no shapes are present this function will return 0. When programming with std::vector<sf::Shape *>::size_type one can treat them as integers.

#### `const sf::Shape *getShape(uint32_t) const`



#### `std::vector<sf::Shape *>::size_type addShape(sf::Shape &)`



#### `const sf::Shape *removeShape(uint32_t)`



#### `void setOrigin(float, float)`



#### `void setOrigin(const sf::Vector2f &)`



#### `void setPosition(float, float)`



#### `void setPosition(const sf::Vector2f &)`



#### `void move(float, float)`



#### `void move(const sf::Vector2f &)`



#### `void setRotation(float)`



#### `void rotate(float)`



#### `void setScale(const sf::Vector2f &)`



#### `void setScale(float, float)`



#### `void scale(const sf::Vector2f &)`



#### `void scale(float, float)`



#### `sf::FloatRect getLocalBounds() const`



#### `sf::FloatRect getGlobalBounds() const`



#### `bool collides(const BoundingShape &, sf::Vector2f &, const sf::Transformable &, const sf::Transformable &) const`

