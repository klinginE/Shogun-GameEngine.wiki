## The Big Picture

Shogun is built on top of SFML and is written in C++. More importantly it follows a Model View Controller (MVC) paradigm. The View component of Shogun is handled exclusively by SFML, however Shogun provides its own API for the user to use when interacting with the View. It is also important to note that Shogun does not prohibit the use of SFML's own API, but when using Shogun we would prefer the use of our API over that of SFML because it will guarantee to conform to the MVC paradigm that Shogun expects.

![MVC Diagram](https://github.com/klinginE/Shogun-GameEngine/blob/master/docs/diagrams/2000px-ModelViewControllerDiagram.svg.png)

Both the Model and Controller are provided by Shogun, however some of the Model, such as graphics, is done in SFML. Shogun makes parts of the the Model and Controller visible to the user through its API. In addition, when extending abstract classes of Shogun provides default virtual function that will handle most cases, but for extra functionality the user may need to implement some virtual members. Therefore, the developer will need to be familiar to these portion of the Model and Controller if they are to override these methods.

## Modules

Currently Shogun has two modules

1. Management
2. Elements

#### Management

The Management module provides all the classes for the user to run their game. It contains controller classes that handle the game states and manages the game loop. It also contains manager classes that keep track of image and other resources as well as additional game elements.

#### Elements

The elements module contains classes that make up the objects inside the game. Not all elements have graphical representations, but all of them make up the game Model.

#### List of Classes

| Management |
|:-----------|
| [GameLoop](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameLoop-class-reference) |
| [StateManager](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::StateManager-class-reference) |
| [InputManager](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::InputManager-class-reference) |
| [GameState](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameState-class-reference) |
| [GameWorld](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWorld-class-reference) |
| [GameWindow](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::GameWindow-class-reference) |

| Elements |
|:---------|
| [BoundingShape](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::BoundingShape-class-reference) |
| [AnimatedSprite](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::AnimatedSprite-class-reference) |
| [Entity](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::Entity-class-reference)|
| [Component](https://github.com/klinginE/Shogun-GameEngine/wiki/sg::Component-class-reference)|