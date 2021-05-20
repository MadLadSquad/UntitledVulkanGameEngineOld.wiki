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
class ScriptableObjectManager;
```
We should also note that those classes do not derive from `class ScriptableObject` since they all have different functionality and need to be different
### Generating ScriptableObjects
To generate scriptable objects you can use the [UVKBuildTool](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/UVKBuildTool) or use the [in editor BuildTool interface](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Guide-To-the-Editor).
## Levels
todo
## The Scriptable Object class
The `ScriptableObject` class is the simplest of them all. It just contains the 3 interfaces, as well as a constructor and destructor. To create a simple game object you would first need to generate the file, after that you need to write logic in the virtual functions and after that you can call these events in your ScriptableObjectManager class for the given Level.

## ScriptableObjectManager
todo
# Game Modes
todo
# Game States
todo
# Game Instances
todo
# Player States
todo