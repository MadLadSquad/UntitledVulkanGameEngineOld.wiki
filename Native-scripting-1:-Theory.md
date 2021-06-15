# Scriptable Objects
Scriptable objects are classes that can be used for scripting in the engine. They contain 3 virtual functions listed below:
```cpp
virtual void beginPlay();
virtual void tick(float deltaTime);
virtual void endPlay();
```
And the base class defines them as interfaces. This is a list of all scriptable object classes:
```cpp
class ScriptableObject;
class GameMode;
class GameState;
class GameInstance;
class Level;
class PlayerState;
class PlayerController;
class Pawn;
```
We should also note that those classes do not derive from `class ScriptableObject` since they all have different functionality and need to be different
### Generating ScriptableObjects
To generate scriptable objects you can use the [UVKBuildTool](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/UVKBuildTool) or use the [in editor BuildTool interface](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Guide-To-the-Editor).
## Levels
Levels can open, close and create level files but they can also have 3 interfaces that can be extended with further functionality

Levels also store pointers to a GameMode and GameInstance which they use to manage all other classes, except ScriptableObjects
## The Scriptable Object class
The `ScriptableObject` class is the simplest of them all. It just contains the 3 interfaces, as well as a constructor, destructor, a name, an id, a devname and an array of entity pointers. 

To create a simple game object you would first need to generate the file, write logic in the virtual functions and have a level with an entity with the corresponding name, id and devname attributes . When calling functionality for the entities iterate the array and use the registry to take advantage of the ECS functionality 
## Game Modes
Game modes are small classes that are used to define the rules of the game, they have the regular 3 interfaces

They also contain pointers to:
- A Pawn
- A Game State
- A Player State
- A Player Controller
## Game States
Game states are are used to define and track the state of the game, they have the regular 3 interfaces
## Game Instances
Game Instances are the first things to run after the initialization of the runtime. They are mostly used for important setup and cleanup
## Player States
Player states are are used to define and track the state of the individual player, they have the regular 3 interfaces