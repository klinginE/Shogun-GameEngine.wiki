GameLoop is a singleton class that keeps the game running. It manages the screen, and calls the current state's handleInput, update, and draw functions.

## Constructors

As a singleton, GameLoop has no constructors.

## Public Member Functions

    static GameLoop & inst()
    void init(const sf::Vector2u &windowDimensions,
              const sf::String &windowName)
    void start()
    sf::RenderWindow &getRenderWindow()

## Member Function Documentation

#### `GameLoop &inst()`

Used to access all the other member functions. As an example: `sg::GameLoop.inst().start()`

#### `void init(const sf::Vector2u windowDimensions, const sf::String windowName)`

Initializes the SFML graphics window. The window's dimensions are set to `windowDimensions`, and the window's name is set to `windowName`.

#### `void start()`

Starts the gameloop. This function gives control of the program over to Shogun.

#### `sf::RenderWindow &getRenderWindow()`

Returns the SFML render window. This function is used to access the SFML render window from anywhere. Using this function, developers can do several things including getting/setting the size of the window and setting the window to fullscreen. Developers can even take a screenshot using this function.