### Rendering Entities
Getting things rendering is an important first stage in development. Luckily, Shogun makes this easy by automatically rendering any sg::Entity that is visible in a world that belongs to the current state. To accomplish this we must give our game state object at least one window and at least one world. Then we must point the window to the world we want to render and then add entities to the world. There can be multiple windows and worlds per game state and multiple entities per world, but each window can only point to one world at a time. The window will automatically render any entities in the world that are within its bounds. The window has two sets of bounds. The fist set determines its placement and size in the sf::RenderWindow of the game. The second bounds determines its placement and size in the world.

### Putting it all together
The code sections below creates a splash screen that demonstrates simple rendering and interacts with the update loop. This code can also be found in the 'samples/splashScreen/' directory of the Shogun repository.

### MainGame.hpp
We use this header files as as simple way of consistently accessing global information. This keeps the game consistent across all states of the game by defining several static variables.

    #pragma once

    //c++ includes
    #include <string>

    #define SCREEN_PERCENTAGE 0.85f

    class MainGame {

        public:
            static const bool IS_WINDOWS;
            static const std::string PATH_DELIM;

            static const std::string RESOURCE_PATH;
            static const std::string FONTS_DIR;
            static const std::string IMAGES_DIR;

            static const std::string GAME_NAME;

            static const sf::Vector2u GAME_SIZE_SMALL;
            static const sf::Vector2u GAME_SIZE_FULL;

        private:
            static sf::Vector2u getScreenSize(bool);

    };

### MainGame.cpp
The main game code first sets all static members of MainGame.hpp, then it starts the game up using an object of our extended TitleState class. The GAME_SIZE_SMALL is set to be 85% of the screens size and that is the size of the screen this game will start out in. Later on in this how-to we show how Shogun can be used to transition between the small screen and full screen.

    //Shogun Includes
    #include <Shogun/Management/GameLoop.hpp>
    #include <Shogun/Management/StateManager.hpp>

    //SFML Includes
    #include <SFML/Graphics.hpp>

    //myGame Includes
    #include "MainGame.hpp"
    #include "TitleState.hpp"

    #if defined(WIN32) || defined(_WIN32) || defined(__WIN32) && !defined(__CYGWIN__)
    const bool MainGame::IS_WINDOWS = true;
    const std::string MainGame::PATH_DELIM = "\\";
    #else
    const bool MainGame::IS_WINDOWS = false;
    const std::string MainGame::PATH_DELIM = "/";
    #endif

    const std::string MainGame::RESOURCE_PATH = "resources";
    const std::string MainGame::FONTS_DIR = "fonts";
    const std::string MainGame::IMAGES_DIR = "images";

    const std::string MainGame::GAME_NAME = "My Game";

    const sf::Vector2u MainGame::GAME_SIZE_SMALL = MainGame::getScreenSize(false);
    const sf::Vector2u MainGame::GAME_SIZE_FULL = MainGame::getScreenSize(true);

    sf::Vector2u MainGame::getScreenSize(bool fullScreen) {

        sf::VideoMode vm = sf::VideoMode::getDesktopMode();
        if (fullScreen)
            return sf::Vector2u(vm.width, vm.height);

        return sf::Vector2u(static_cast<uint32_t>(static_cast<float>(vm.width) * SCREEN_PERCENTAGE),
                            static_cast<uint32_t>(static_cast<float>(vm.height) * SCREEN_PERCENTAGE));

    }

    int main(int argc, char *argv[]) {

        sg::GameLoop::inst().init(MainGame::GAME_SIZE_SMALL,
                                  MainGame::GAME_NAME);
        TitleState ts;
        sg::StateManager::inst().pushState(ts);
        sg::GameLoop::inst().start();

        return 0;

    }

### BaseState.hpp
Using what we learned from the previous how-to, we want to have a consistent base state for all states in our game. This header file defines a basic state for our game.

    #pragma once

    #include <Shogun/Management/GameState.hpp>

    #include "MainGame.hpp"

    class BaseState : public sg::GameState {

        protected:
            sg::InputManager im;

        public:
            BaseState();

    };

### BaseState.cpp
The base state class only implements a single constructor and no other functions. The constructor adds three actions to the input manager and sets the state's input manager. The first action is triggered when a key is pressed. Specifically, when the escape key is pressed then the game will toggle between the small screen and big screen. The second action pauses the game when it looses focus, and the final action resumes the game when focus is gained.

    #include "BaseState.hpp"

    BaseState::BaseState() :
    sg::GameState()
    {

        this->im.addAction(sf::Event::EventType::KeyPressed, [=](const sf::Time t, const sf::Event e) {
            if (e.key.code == sf::Keyboard::Escape) {

                sf::Vector2u size = sg::GameLoop::inst().getRenderWindow().getSize();
                if (size == MainGame::GAME_SIZE_FULL)
                    sg::GameLoop::inst().init(MainGame::GAME_SIZE_SMALL,
                                              MainGame::GAME_NAME);
                else
                    sg::GameLoop::inst().init(MainGame::GAME_SIZE_FULL,
                                              MainGame::GAME_NAME,
                                              sf::Style::Fullscreen);

            }
        });
        this->im.addAction(sf::Event::EventType::LostFocus, [=](const sf::Time t, const sf::Event e) {
            sg::GameLoop::inst().pause();
        });
        this->im.addAction(sf::Event::EventType::GainedFocus, [=](const sf::Time t, const sf::Event e) {
            sg::GameLoop::inst().resume();
        });
        this->setInputManager(this->im);

    }

### TitleState.hpp
Finally, we get to the main state of this how-to. For this game we are having the title state start our game and display the Shogun game engine logo. We will have the logo fade in and out as time passes.

    #pragma once

    //Shogun includes
    #include <Shogun/Management/GameWindow.hpp>
    #include <Shogun/Management/GameWorld.hpp>

    //myGame includes
    #include "MainGame.hpp"
    #include "BaseState.hpp"

    #define FADE_RATE 1
    #define FADE_DELAY 30

    class TitleState : public BaseState {

        private:
            sg::GameWindow tWindow;
            sg::GameWorld tWorld;
            sf::Font arial;
            sf::Text developed;
            sf::Texture logoTexture;
            sf::Sprite logoSprite;
            sg::Entity textEntity;
            uint32_t fadeTimer = 0;
            bool fadeIn = true;
            int fadeAlpha = 0;

        public:
            TitleState();
            void update(const sf::Time &tslu);

    };

### TitleState.cpp
The bulk of the code resides in the constructor. During construction there are four main steps. The first step is to set up the window and world. The world contains entities that the window will render if they are within its bounds. The window size and position of the window in the screen are given as a percentage of the RenderWindow's size. The position and size of the window in the world is given in world coordinates. In order to guarantee that the rendering of objects are not skewed the size of the window in the world must have the same aspect ratio of the size in the world. The second step is to set the development text. This requires us to load the a font first. Because we are fading the text in and out we have to set the text color so that the alpha is set to 0 to start out. The next step is to load the logo as a sprite and also set its alpha to 0. The last step is to set the entities position and add it to the world. The update function changes the alpha value of the text and the logo and causes these elements to fade in and out at a reasonable rate.

    #include "TitleState.hpp"

    #include <iostream>

    TitleState::TitleState() :
    BaseState()
    {

        //Init window
        this->tWindow.setWorld(this->tWorld);
        this->tWindow.setPosInScreen(sf::Vector2f(0.0f, 0.0f));
        this->tWindow.setSizeInScreen(sf::Vector2f(1.0f, 1.0f));
        this->tWindow.setSizeInWorld(sf::Vector2f(MainGame::GAME_SIZE_FULL.x, MainGame::GAME_SIZE_FULL.y));
        this->tWindow.setPosInWorld(this->tWindow.getSizeInWorld()/2.0f);
        this->addWindow(tWindow);
        this->addWorld(tWorld);

        //Load font
        std::string fontPath(MainGame::RESOURCE_PATH + MainGame::PATH_DELIM + MainGame::FONTS_DIR + MainGame::PATH_DELIM + "arial.ttf");
        if (!arial.loadFromFile(fontPath))
            std::cerr << "Error, could not load font from file at: " << fontPath << std::endl;

        //Set developed text
        this->developed.setCharacterSize(30);
        this->developed.setStyle(sf::Text::Regular);
        this->developed.setColor(sf::Color(255, 255, 255, this->fadeAlpha));
        this->developed.setFont(arial);
        this->developed.setString("Developed Using Shogun Game Engine");
        this->developed.setOrigin(this->developed.getLocalBounds().width / 2.0f, this->developed.getLocalBounds().height / 2.0f);
        this->developed.move(0.0f, 60.0f);
        this->textEntity.addDrawable(this->developed, false);

        //Set logo image
        this->logoTexture.loadFromFile(MainGame::RESOURCE_PATH + MainGame::PATH_DELIM + MainGame::IMAGES_DIR + MainGame::PATH_DELIM + "shogunLogo_white.png");
        this->logoSprite.setTexture(this->logoTexture);
        const sf::Color lcolor = this->logoSprite.getColor();
        this->logoSprite.setColor(sf::Color(lcolor.r, lcolor.g, lcolor.b, this->fadeAlpha));
        this->logoSprite.setOrigin(this->logoSprite.getLocalBounds().width / 2.0f, this->logoSprite.getLocalBounds().height / 2.0f);
        this->logoSprite.scale(0.25f, 0.25f);
        this->logoSprite.move(0.0f, -60.0f);
        this->textEntity.addDrawable(this->logoSprite);

        //Set position of entity and add it to the world
        this->textEntity.setPosition(this->tWindow.getSizeInWorld()/2.0f);
        this->tWorld.addEntity(this->textEntity);

    }

    void TitleState::update(const sf::Time &tslu) {

        BaseState::update(tslu);

        fadeTimer += tslu.asMilliseconds();
        if (fadeTimer >= FADE_DELAY) {

            if (this->fadeIn)
                this->fadeAlpha += FADE_RATE;
            else
                this->fadeAlpha -= FADE_RATE;
            if (this->fadeAlpha > 255) {

                this->fadeAlpha = 255;
                this->fadeIn = false;

            }
            if (this->fadeAlpha < 0) {

                this->fadeAlpha = 0;
                this->fadeIn = true;

            }
            const sf::Color dcolor = this->developed.getColor();
            this->developed.setColor(sf::Color(dcolor.r, dcolor.g, dcolor.b, this->fadeAlpha));
            const sf::Color lcolor = this->logoSprite.getColor();
            this->logoSprite.setColor(sf::Color(lcolor.r, lcolor.g, lcolor.b, this->fadeAlpha));
            fadeTimer = 0;

        }

    }

### Makefile
This Makefile compiles is an example of how this code can be compiled.

    CC=g++
    CFLAGS=-c -g -Wall -pedantic -std=c++11
    LIB_FLAGS=-lsfml-graphics -lsfml-window -lsfml-system -lshogun-all
    OPENMP_FLAGS=-fopenmp
    SOURCES=BaseState.cpp TitleState.cpp MainGame.cpp
    OBJECTS=$(SOURCES:.cpp=.o)
    EXECUTABLE=myGame

    all: $(SOURCES) $(EXECUTABLE)

    $(EXECUTABLE): $(OBJECTS)
            $(CC) $(OPENMP_FLAGS) -o $@ $(OBJECTS) $(LIB_FLAGS)

    .cpp.o:
            $(CC) $(OPENMP_FLAGS) $(CFLAGS) $< -o $@ $(LIB_FLAGS)

    clean:
            rm *.o $(EXECUTABLE)