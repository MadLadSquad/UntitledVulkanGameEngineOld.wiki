## Usage
Actors are objects that live in the scene and represent everything from a simple static cube to a host of a pawn.

Actors are part of the engine's ECS(Entity Component System). There are a log of great articles about ECS' but here is a summary
```
The E stands for Entity, this is the object that is being manipulated - in our case Actors
The C stands for Component, components are attached to an entity and contain data about it
The S stands for System, systems are the code responsible for manipulating the data in the components

In a purist type of ECS, an entity will be an ID that represents a handle in a pool, the component will store data and the system will be a class/collection of functions that modify the components.
```
You can kind of see how the whole scripting API wraps around the whole concept of an ECS. 

The main difference between the purist ECS and our implementation is that we use some OOP concepts with the ECS. 

For example every gameplay class derives from their respective abstract data type. We use inheritance to allow for easy C++ scripting. We also have main systems embedded as member functions in our components, in order for them to access any data the component holds

***

You can access all functions related to the ECS from the ECS interface.

To remove all actors in the scene call
```cpp
ECS::clear();
```
To get an actor whose identifiers you have available call
```cpp
auto* actor = ECS::getActorWithIdentifiers(<name>, <id>, <dev-name>);
```
To execute a function for every actor in the actor pool call
```cpp
ECS::each(<a function pointer/lambda that takes an actor pointer>);
```
To execute a function for every actor with a given component call
```cpp
ECS::forEveryComponent<Type>(<function pointer/lambda that takes an actor pointer>);
```

This is it for the ECS interface. You can now use this to grab an actor from the scene

***

Now that you have an actor you can use it's member functions to modify it

To create an actor from scratch decide on identifiers and call the non-default constructor or the create function
```cpp
actor.create(<name>, <id>, <devname>);
```
To add a component to an actor call
```cpp
auto& component = actor.add<Type>();
```
To get a component from an actor call
```cpp
auto& component = actor.get<Type>();
```
To remove a component call
```cpp
actor.remove<Type>();
```
To check if an actor has a component call
```cpp
if (actor.has<Type>()) doStuff();
```
To destroy an actor call 
```cpp
actor.destroy();
```

***

Now that you have learnt how to use the ECS you can begin learning about all the component types the engine supports

## Additional information for game developers
You may already know this but this game engine uses the `entt` entity component system library under the hood. This means that the whole actor API is just a light wrapper around `entt`