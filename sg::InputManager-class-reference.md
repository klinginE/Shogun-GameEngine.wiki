The input manager contains mappings from key presses to function calls. This allows developers to map input to logic without having to process the input themselves.

## Constructors

    InputManger()

## Public Member Functions

    void addAction(int key, std::function<void()> callback)
    void clearAction(int key)
    std::function<void()> getAction(int key)
    void processInput()

## Constructor Documentation

#### `InputManger()`

The constructor for InputManager does nothing.

## Member Function Documentation

#### `void addAction(int key, std::function<void()> callback)`

Maps the key to call the callback function when pressed.

#### `void clearAction(int key)`

Clears the action that triggers when the key is pressed.

#### `std::function<void()> getAction(int key)`

Returns the function that is called when the key is pressed.

#### `void processInput()`

Checks which keys are currently pressed and calls the corresponding functions that map to pressed keys.