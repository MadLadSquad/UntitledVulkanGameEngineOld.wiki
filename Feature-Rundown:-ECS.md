An [ECS(Entity Component System)](https://en.wikipedia.org/wiki/Entity_component_system) is a system which handles data related to actors, components and events in the engine. Our ECS is based on [EnTT](https://github.com/skypjack/entt) which is an industry-standard implementation used by many games, most notably Minecraft from Mojang.
## Actors
Actors are identifier objects containing 4 properties:
- Attachment of components
- Owning a name
- Owning an ID
- Owning a type
## Components
Components are simple structs that can be attached to an actor to provide functionality. They vary in type but they are mostly data only.
## Registry
The registry acts as a container for actors and their components. It's also the only data structure that has write access to actors and components so you are going to need to use it as an interface later on down the line when we get to making our own actors
## Events 
Events are the primary way of scripting. Events are functions that are called at specific points in our game loop and are automatically managed by an [event manager](). They provide an easy interface to access Actors and Components.  
## The level system and our ECS. 
The level system is a system where we store game objects and data into YAML/binary files(called levels). When opening a level the whole registry is cleared meaning all of our actors are destroyed. When we open a file, we parse it, we do error checks to see if the file is corrupted and we create a new registry filled with the new actors specified in the YAML/binary file. Events are triggered, systems are called and our renderer starts. 
## Visualization of the whole process
![](https://cdn.discordapp.com/attachments/747210943188041861/794222353512661002/Untitled.jpg)
## Making an actor and adding components
We make an actor by creating an actor variable and setting it to be equal to `registry.createActor("actorname");` like this:
```cpp
Actor act = registry.createActor("actorname");
```
This will assign a name and a UUID(Universal Unique Identifier) to the actor. Next, we can add a component by calling the `addComponent` function, which creates a component, assigns it to the actor and returns a component reference. You should know that by default we add a `UVK::CoreComponent` with the `createActor` function so here we are adding a mesh component:
```cpp
auto& component = registry.addComponent<UVK::MeshComponent>(act);
```
After that, you can use this reference to call functions and manage variables in the component. If we added a component but we wanted to access it again, maybe in another file we can use the `getComponent` function which returns a component reference:
```cpp
auto& component = registry.getComponent<UVK::MeshComponent>(act);
```
Finally, if we wanted to remove a component we can use the `removeComponent` function
```cpp
registry.removeComponent<UVK::MeshComponent>(act);
```
And if we want to destroy the whole actor we can use the `destroyActor` function:
```cpp
registry.destroyActor(act);
```
## End notes
Now that you know how to use the ECS we recommend learning about [native scripting](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Native-Scripting-1:-Creating-a-simple-actor)