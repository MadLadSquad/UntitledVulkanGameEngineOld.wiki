Use this as a roadmap for learning scripting
1. [Levels](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BEU%5D-Levels)
2. [Game Mode](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BU%5D-Game-mode)
3. [Game Instance](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BU%5D-Game-Instance)
4. [Player controller](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BEU%5D-Player-controller)
5. [Pawns](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BU%5D-Pawns)
6. [Scriptable Objects](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BEU%5D-Scriptable-Objects)
7. [Player state](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BU%5D-Player-state)
8. [Game state](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BU%5D-Game-State)

## Theory
But before heading into creating your first level you need to learn some theory about the event system.

The classes in the list above are what we refer to as gameplay classes. Every gameplay class has 1 thing in common with the others and that is the event functions listed below:
```cpp
virtual void tick(float deltaTime);
virtual void beginPlay();
virtual void endPlay();
```
These functions be automatically called in the appropriate scenarios.

#### tick
The tick function will get called every frame until the death of the given class

#### beginPlay
The beginPlay function will only be called when the class is created for the first time

#### endPlay
The endPlay function will only be called when the class is near destruction for the reasons listed below
1. A level was opened
2. The application was closed
3. The given class had to be replaced by another

#### Constructor and Destructor
The constructor should only be used for initialization of variables or for functionality that isn't dependent on the engine's features. The destructor should only free memory or reset variables to some value. For any other functionality related to any engine feature use the begin and end events

### Hierarchy
The hierarchy of classes looks like this:
![Hierarchy](https://cdn.discordapp.com/attachments/789935499706892341/879757157036339240/unknown.png)

You might notice that one class is missing and that is the `Scriptable Object` class. This is because they are independent of the hierarchy and are entirely owned by the engine's systems

So as you can see there is a clear division between all types of gameplay class so choosing the right one for the job is critical to your application's inner functionality