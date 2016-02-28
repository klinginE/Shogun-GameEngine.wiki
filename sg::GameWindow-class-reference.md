GameWindow manages the rendering of a specific portion of a game world. Each entity in the world is checked to see if it is within the bounds of the game window, and then is rendered if at least part of it is visible. GameWindow will sort the entities before rendering according to a render order, which can be changed by supplying a lambda function.

The underlying functionality of GameWindow is the [SFML View](http://www.sfml-dev.org/documentation/2.0/classsf_1_1View.php). When changing size, position, and rotation of the game window, the same operations are done to a view that the game window manages. Also, SFML's render window is set to render to the view.

## Constructors

    GameWindow()
    GameWindow(const GameWorld &)
    GameWindow(const GameWorld &, const sf::Vector2f &,
               const sf::Vector2f &, const sf::Vector2f &,
               const sf::Vector2f &, float)
    GameWindow(const GameWorld &, const sf::Vector2f &,
               const sf::Vector2f &, const sf::Vector2f &,
               const sf::Vector2f &)
    GameWindow(const GameWorld &, const sf::Vector2f &,
               const sf::Vector2f &, float)
    GameWindow(const GameWorld &, const sf::Vector2f &,
               const sf::Vector2f &)

## Public Member Functions

    virtual void render()
    void setWorld(const GameWorld &)
    const GameWorld * getWorld() const
    void setPosInScreen(const sf::Vector2f &)
    const sf::Vector2f & getPosInScreen() const
    void setSizeInScreen(const sf::Vector2f &)
    const sf::Vector2f & getSizeInScreen() const
    void setPosInWorld(const sf::Vector2f &)
    const sf::Vector2f & getPosInWorld() const
    void setSizeInWorld(const sf::Vector2f &)
    const sf::Vector2f & getSizeInWorld() const
    void setRotInWorld(float)
    float getRotInWorld() const
    void setRenderOrder(std::function<bool(const Entity &, const Entity &)>)
    const sf::View * getView() const

## Constructor Documentation

#### `GameWindow()`

The default constructor for GameWindow. Sets the window to fill the screen, and be centered around the (0,0) point in its world with no rotation. Also, it defaults to have no world, so a world must be set after using the default constructor.

#### `GameWindow(const GameWorld &)`

A constructor that initializes the GameWindow's reference to its world. The positions, sizes, and rotation is set to be their default values (described in `GameWindow()`).

#### `GameWindow(const GameWorld & world, const sf::Vector2f & positionInScreen, const sf::Vector2f & sizeInScreen, const sf::Vector2f & positionInWorld, const sf::Vector2f & sizeInWorld, float rotationInWorld)`

Initializes the world reference, position in screen, size in screen, position in world, size in world, and rotation in world.

#### `GameWindow(const GameWorld & world, const sf::Vector2f & positionInScreen, const sf::Vector2f & sizeInScreen, const sf::Vector2f & positionInWorld, const sf::Vector2f & sizeInWorld)`

Initializes the world reference, position in screen, size in screen, position in world, and size in world.

#### `GameWindow(const GameWorld & world, const sf::Vector2f & positionInWorld, const sf::Vector2f & sizeInWorld, float rotationInWorld)`

Initializes the world reference, position in world, size in world, and rotation in world.

#### `GameWindow(const GameWorld & world, const sf::Vector2f & positionInScreen, const sf::Vector2f & sizeInScreen)`

Initializes the world reference, position in screen, and size in screen.

## Member Function Documentation

#### `virtual void render()`

Renders entities in the world that are within the bounds of the game window.

#### `void setWorld(const GameWorld & newWorld)`

Sets the world reference that this game window is pointing to.

#### `const GameWorld * getWorld() const`

Gets the address of the world that this game window is pointing to.

#### `void setPosInScreen(const sf::Vector2f &)`

Sets the position of the top left of this game window in the screen.

#### `sf::Vector2f getPosInScreen() const`

Gets the position of the top left of this game window in the screen.

#### `void setSizeInScreen(const sf::Vector2f &)`

Sets the size of this game window in the screen. A width or height of 1.0 means the window fills the whole width or height of the screen.

#### `sf::Vector2f getSizeInScreen() const`

Gets the size of this game window in the screen.

#### `void setPosInWorld(const sf::Vector2f &)`

Sets the position of the center of this game window within the world.

#### `sf::Vector2f getPosInWorld() const`

Gets the position of the center of this game window within the world.

#### `void setSizeInWorld(sf::Vector2f)`

Sets the size of this game window within the world.

#### `sf::Vector2f getSizeInWorld()`

Gets the size of this game window within the world.

#### `void setRotInWorld(float)`

Sets the rotation of this game window within the world in degrees.

#### `float getRotInWorld() const`

Gets the rotation of this game window within the world in degrees.

#### `void setRenderOrder(std::function<bool(const Entity &, const Entity &)>)`

Sets the render order to be controlled by the supplied lambda function.

An example for setting a vertical render order:

    sg::GameWindow gameWindow;
    gameWindow.setRenderOrder([=](const Entity &e1, const Entity &e2)->bool {
        return e1.getPosition().y > e2.getPosition().y;
    });

#### `const sf::View * getView() const`

Gets a reference to the SFML view that this render window manages.