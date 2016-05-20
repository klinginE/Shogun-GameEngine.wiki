### About GameState
Shogun is a state-based game engine. This means that while the game is running it is in a given state. Getting things up and running requires a sg::GameState object. In order to take full advantage of Shogun extending the sg::GameState class is highly recommended. When a user interacts with the game certain events are triggered. If one wants a consistent response to a given action across all states of the game, then we recommend extending sg::GameState to add code that handles a consistent take on these actions taken by a player of the game. From there one can then extend that extended state for each new state of the game.

### About input managers
In Shogun each sg::GameState object has an sg::InputManager object as one of its private members. This sg::InputManager is a way for developers to interact with sf::Events. When an sf::Event happens the main game loop will check the current sg::GameState's sg::InputManager object to see if there is an action associated with the sf::Event. In order to associate an event with an action a developer needs to add a function to the states sg::InputManager object. The code below is a demonstration how this is done, as well as a basic consistent sg::GameState extension for future extended states.

### Simple State Header File
    #pragma once

    #include <Shogun/Management/GameState.hpp>

    class MyState : public sg::GameState {

        protected:
            sg::InputManager im;
            bool paused = false;

        public:
            MyState();

    };

### Simple State Implementation File
    #include "MyState.hpp"

    MyState::MyState() :
    sg::GameState()
    {

        this->im.addAction(sf::Event::EventType::KeyPressed, [=](const sf::Time t, const sf::Event e) {
            if (e.key.code == sf::Keyboard::Escape) {

                sf::Vector2u size = sg::GameLoop::inst().getRenderWindow().getSize();
                if (size == sf::Vector2u(1633, 768))                   //Size of full screen
                    sg::GameLoop::inst().init(sf::Vector2u(1388, 652), // 85% of full screen size
                                              "My Game");
                else
                    sg::GameLoop::inst().init(sf::Vector2u(1633, 768), //Size of full screen
                                              "My Game",
                                              sf::Style::Fullscreen);

            }
        });
        this->im.addAction(sf::Event::EventType::LostFocus, [=](const sf::Time t, const sf::Event e) {
            this->paused = true;
        });
        this->im.addAction(sf::Event::EventType::GainedFocus, [=](const sf::Time t, const sf::Event e) {
            this->paused = false;
        });
        this->setInputManager(this->im);

    }

### About The Code
The above code demonstrates how several actions can be added to a given state's input manager. Upon pressing the escape key the game should toggle in and out of full screen mode. In addition whenever the game looses focus a paused flag is set. Likewise, when the game gains focus paused is unset. This flag can be used by extended classes of this class to pause the states's update loop.