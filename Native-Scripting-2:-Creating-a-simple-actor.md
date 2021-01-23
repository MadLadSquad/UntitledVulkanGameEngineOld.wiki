## Creating a class
To create a simple actor class, open up the editor, click on File, New, Actor. A prompt will come up asking for a name, select your name for the actor. We are going to call our actor `LeActor` and we are going to work on it in the following chapters.
## Using the event system
After you have made your actor you are going to see that your constructor is already set to bind to the event system using the function
```cpp
events.createObj(this)
```
This function adds your current ScriptableObject derived class to the event system. When you package your game for playing you are going to see those events get executed.
### Events
There are 3 types of events: Begin, Tick, End
- Begin - before the game loop starts
- Tick - in the game loop, happens every frame
- End - when the game loop finishes
## Adding code to our Actor 
The most basic actor is one that prints messages to the console and to a file. We can update our LeActor.cpp file to print warnings to check if a given system works.
```cpp
void UVK::LeActor::beginPlay()
{
    logger.consoleLog("Start of the game loop", WARNING);
}

void UVK::LeActor::tick(float deltaTime)
{
    logger.consoleLog("Ticking", WARNING);
}

void UVK::LeActor::endPlay()
{
    logger.consoleLog("End of the game loop", WARNING);
}
```
## MORE
TODO
