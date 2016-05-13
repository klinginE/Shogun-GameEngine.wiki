# How-To Start a Game
Before we get into some code lets first introduce some Shogun basics.

### About Shogun Modules and Including Header Files
Shogun has two modules Management and Elements. Management is used for the structure of the game and Elements is used for objects that make up the model of the game. When including header files from these modules the pastern is as follows: #include\<Shogun/ModuleName/ClassName.hpp\>.

### About Namespaces
Shogun in built off of SFML and uses classes from its library. As such, the SFML namespace is "sf" which is used for all SFML objects. Shogun also has a namespace, "sg". Simply put, whenever using an object from SFML use the "sf" namespace and whenever using a Shogun object use the "sg" namespace.

### Simple Main Function
When using Shogun starting up a game is very easy, all we need is to init a game loop, give the state manager a state and start up the loop. The code below gives a quick example of how this can be done.

    //Shogun Includes
    #include <Shogun/Management/GameLoop.hpp>
    #include <Shogun/Management/GameState.hpp>
    #include <Shogun/Management/StateManager.hpp>

    //SFML Includes
    #include <SFML/Graphics.hpp>

    int main(int argc, char *argv[]) {

        sg::GameLoop::inst().init(sf::Vector2u(1152, 648), //Size of window for game
                                  "My Game");              //Name of window for game
        sg::GameState gs;
        sg::StateManager::inst().pushState(gs);
        sg::GameLoop::inst().start();

        return 0;

    }

These few lines of code is all it takes to get thing started. There is a lot more to be done before a we have a functioning game, but this will give us a solid base to work from.

### How to compile the code
When compiling Shogun code we must make sure to link in both SFML libraries and the Shogun library. Use the following line to compile the code into a working executable.

    g++ -fopenmp -std=c++11 -o myGame gameCode.cpp -lsfml-graphics -lsfml-window -lsfml-system -lshogun-all

Make sure to include the -fopenmp, -std=c++11, -lsfml-graphics, -lsfml-window, -lsfml-system, and -lshogun-all flags as all of which are required to compile. Upon running the code you should see a black window appear in the middle of your screen.