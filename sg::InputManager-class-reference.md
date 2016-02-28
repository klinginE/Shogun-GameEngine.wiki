The input manager contains mappings from events to function calls. This allows developers to have logic to respond to SFML events such as window closing, window re-sizing, mouse moving, etc.

## Public Member Functions

    void addAction(sf::Event::EventType,
                   std::function<void(const sf::Time,
                                      const sf::Event)>)
    void clearAction(sf::Event::EventType)
    std::function<void(const sf::Time, const sf::Event)> getAction(sf::Event::EventType) const
    void processInput(sf::Event::EventType)

## Member Function Documentation

#### `void addAction(sf::Event::EventType, std::function<void(const sf::Time, const sf::Event)> callback)`

Maps the event-type to call the callback function when the event occurs.

#### `void clearAction(sf::Event::EventType)`

Clears the action that triggers when the event of type event-type occurs.

#### `std::function<void()> getAction(sf::Event::EventType)`

Returns the function that is called when the event of type event-type occurs.