## Creating a class
To create a simple game mode class, open up the editor, click on `File -> New -> Game mode`. A prompt will come up asking for a name, select the name for the class. We are going to call our game mode `Startup`. This is going to generate our file. Now we are going to need to add events to this game mode.
## Adding code to our Game mode class
So to start we are going to add simple console logging to our game mode
```cpp
void UVK::Startup::beginPlay()
{
    logger.consoleLog("Start of the game loop", WARNING);
}

void UVK::Startup::tick(float deltaTime)
{
    logger.consoleLog("Ticking", WARNING);
}

void UVK::Startup::endPlay()
{
    logger.consoleLog("End of the game loop", WARNING);
}
```
## End notes
Running the program you are going to see that the game mode you made is active and printing yellow text. In the next chapter we are going to make a game instance