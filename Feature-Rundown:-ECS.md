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