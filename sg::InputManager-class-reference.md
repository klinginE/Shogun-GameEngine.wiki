#TODO: class documentation needs updating.

The input manager contains mappings from key presses to function calls. This allows developers to map input to logic without having to process the input themselves.

## Public Member Functions

    void addAction(sf::Event::EventType,
                   std::function<void(const sf::Time,
                                      const sf::Event)>)
    void clearAction(sf::Event::EventType)
    std::function<void(const sf::Time, const sf::Event)> getAction(sf::Event::EventType) const
    void processInput(sf::Event::EventType)

## Member Function Documentation

#### `void addAction(sf::Event::EventType, std::function<void(const sf::Time, const sf::Event)> callback)`

Maps the key to call the callback function when pressed.

#### `void clearAction(sf::Event::EventType)`

Clears the action that triggers when the key is pressed.

#### `std::function<void()> getAction(sf::Event::EventType)`

Returns the function that is called when the key is pressed.

#### `void processInput(sf::Event::EventType)`

Checks which keys are currently pressed and calls the corresponding functions that map to pressed keys.