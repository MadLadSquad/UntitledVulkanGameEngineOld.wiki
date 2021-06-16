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

Next in your level header include the game mode and game instance. After that call the autohandle functions in the source level file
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
Now finally in your level's constructor
```cpp
ginstance* instance = new ginstance();
gameInstance = instance;

gmode* mode = new gmode();
gameMode = mode
```
## The Game Mode
In the game mode include the game state, player state, pawn and player controller. In the constructor add
```cpp
gstate* game = new gstate();
gs = game;

pstate* plState = new pstate();
ps = plState();

player* pwn = new player();
pawn = pwn;

pcontroller* pcont = new pcontroller();
pc = pcont;
```
in your game mode call the same autoHandle functions from before
## The Pawn
In the constructor of your pawn you are going to need to set up your camera
```cpp
camera = GLCamera(FVector(-10.0f, 0.0f, 15.0f), FVector(0.0f, 1.0f, 0.0f), -90.0f, 0.0f, 5.0f, 0.5f);
camera.getProjection().getPlanes() = FVector2(0.1f, 100.0f);
camera.getProjection().getFOV() = 90.0f;
camera.getProjection().getAspectRatio() = (GLfloat)currentWindow.getBufferWidth() / (GLfloat)currentWindow.getBufferHeight();

name = "Mitko";
id = 0;
devName = "a";
```
The name, id and devName variables are used to find a valid entity in the scene
## Next steps
After this is done, we can move on to creating a Scriptable Object