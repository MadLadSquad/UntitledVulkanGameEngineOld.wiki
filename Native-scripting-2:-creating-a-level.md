A level is at the centre of your game. It manages classes such as 
- Game mode
- Game state
- Player state
- Player controller
- Player default pawn

These classes are used to enable scripting in the game engine.

The level class can also open, close, save and create new level files. But remember `Level files ≠ Levels` because level files are just actors and components saved to a file while Levels are a type of scriptable object.
## Events
As all scriptable objects do a level has 3 events:
- Begin
- Tick
- End

Which are called at the game loop at their respective time.
## Structure of a level
A level can hold the following classes
- Game mode
- Game state
- Player state 
- Player controller
- Player default pawn

The level also directly uses the following classes
- Renderer
- Game instance

Note that the level uses auto handler functions to call all tick, begin and end events for the classes accessed by the level class
## Important level functionality
It is important to know that the most important function of a level is to open, close, save and create level files. You can programmatically do this by using the save and open level functions. However, do keep in mind the systems you implement that allow players to save levels since you don't want any strange behaviour on their end.
## Showcase of our code
```cpp
class lvl : public UVK::Level 
{ 
public:
    lvl()
    {
        MyGameInstance* inst = new MyGameInstance(); // This is your user-created game instance being instantiated
        MyGameMode* mode = new MyGameMode(); // This is your user-created game mode being instantiated

        this->gameInstance = &inst;
        this->gameMode = &mode; 
    }

    virtual void beginPlay() override
    {
        beginAutohandle();// This is the begin auto handler that calls all begin functions from the game instance and game mode

        this->open("levellocation.yaml"); // Open Level
        this->save("levelsavelocation.yaml", "name of the level"); // Location for saving and name of the level
    }

    virtual void tick(float deltaTime) override
    {
        tickAutohandle(deltaTime); // This is the tick event auto handler that calls all tick functions from the game instance and game mode
        logger.consoleLog("This happens every frame!", WARNING);
    }

    virtual void endPlay() override
    {
        endAutohandle(); // This is the end event autohandler that calls all end functions from the game instance and game mode
        logger.consoleLog("Game has ended", WARNING);
    }
};

```