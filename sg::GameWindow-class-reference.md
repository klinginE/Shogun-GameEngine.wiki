TODO: Add description here

## Constructors

    GameWindow()
    GameWindow(GameWorld *)
    GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f, sf::Vector2f, sf::Vector2f, float)
    GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f, sf::Vector2f, sf::Vector2f)
    GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f, float)
    GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f)

## Public Member Functions

    virtual void render()
    void setWorld(GameWorld *)
    GameWorld *getWorld()
    void setPosInScreen(sf::Vector2f)
    sf::Vector2f getPosInScreen()
    void setSizeInScreen(sf::Vector2f)
    sf::Vector2f getSizeInScreen()
    void setPosInWorld(sf::Vector2f)
    sf::Vector2f getPosInWorld()
    void setSizeInWorld(sf::Vector2f)
    sf::Vector2f getSizeInWorld()
    void setRotInWorld(float)
    float getRotInWorld()
    sf::View &getView()

## Constructor Documentation

#### `GameWindow()`



#### `GameWindow(GameWorld *)`



#### `GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f, sf::Vector2f, sf::Vector2f, float)`



#### `GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f, sf::Vector2f, sf::Vector2f)`



#### `GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f, float)`



#### `GameWindow(GameWorld *, sf::Vector2f, sf::Vector2f)`



## Member Function Documentation

#### `virtual void render()`



#### `void setWorld(GameWorld *)`



#### `GameWorld *getWorld()`



#### `void setPosInScreen(sf::Vector2f)`



#### `sf::Vector2f getPosInScreen()`



#### `void setSizeInScreen(sf::Vector2f)`



#### `sf::Vector2f getSizeInScreen()`



#### `void setPosInWorld(sf::Vector2f)`



#### `sf::Vector2f getPosInWorld()`



#### `void setSizeInWorld(sf::Vector2f)`



#### `sf::Vector2f getSizeInWorld()`



#### `void setRotInWorld(float)`



#### `float getRotInWorld()`



#### `sf::View &getView()`

