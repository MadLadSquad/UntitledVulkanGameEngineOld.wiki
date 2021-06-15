## The Level
When we generated our files in the install guide under the `Source` folder the files `StartupLevel.hpp` and `StartupLevel.cpp` were created. Since they are already there we will be using them. A great first step would be to create more classes, which are the following:
- Game Instance
- Game State
- Player State
- Player Controller
- Pawn
- Game Mode

You can do that from the editor or if you are using a command line workflow:

Unix: `cd UVKBuildTool/build/ && ./UVKBuildTool --game-instance ginstance && ./UVKBuildTool --game-state gstate && ./UVKBuildTool --game-mode gmode && ./UVKBuildTool --player-state pstate && ./UVKBuildTool --player-controller pcontroller && ./UVKBuildTool --pawn player && cd ../../`

Windows: `cd UVKBuildTool/build/ && UVKBuildTool.exe --game-instance ginstance && UVKBuildTool.exe --game-state gstate && UVKBuildTool.exe --game-mode gmode && UVKBuildTool.exe --player-state pstate && UVKBuildTool.exe --player-controller pcontroller && UVKBuildTool.exe --pawn player && cd ../../`

Next in your level header include the game mode. After that call the autohandle functions in the source level file
```cpp
void UVK::StartupLevel::beginPlay()
{
    beginAutohandle();
}

void UVK::StartupLevel::tick(float deltaTime)
{
    tickAutohandle(deltaTime);
}

void UVK::StartupLevel::endPlay()
{
    endAutohandle();
}
```
Now finally in your level's constructor call
```cpp

```
## The Game Mode

## The Pawn

## Next steps
After this is done, we can move on to creating a Scriptable Object