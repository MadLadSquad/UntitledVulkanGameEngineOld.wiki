# Introduction
An ECS(Entity Component System) is the way we organize data in the engine. We use the ECS to sort data by having a game object called and Actor, a Container which holds Actors, a ActorList which is a map that contains the actors associated with their names and Components which are structs containing data the Actor uses. Our ECS is based on [EnTT](https://github.com/skypjack/entt) and is just a light abstraction of it.
# Using the ECS 
## The ActorList
The actor list is just a hashmap containing all of the components. The key is a `const char*` and the value is the actor. The key is the name of the actor and the value is the corresponding actor.
## The container
The container contains all of the actors and also manages components for the actors. It's a private variable of the Entity class and internally all of the functions related to the ECS use it in some way since it is the only way of modifying actors and components 
## Creating our Actor
The ECS has a few functions. To create an Actor you first need to create an object of UVK::Entity. Next use this object to call the 
```cpp
void CreateActor(String name)
``` 
function. The `String` variable is just a typedef of `const char*`. The name parameter will be the name of that actor you are creating. Keep that in mind as you will need it for use in the ActorList. 

Here is an example:
```cpp
UVK::Entity entity;

entity.CreateActor("ACT");
```
Note: the custom types we use are listed in [here]()
## Adding a component to an actor
To add a component to an actor you use
```cpp
template<typename Component, typename...Args>
void AddComponent(Actor actor, Args...args)
```
where the template arguments are the component you want to add and arguments for the component(values for the struct)

Here is an example:
```cpp
entity.AddComponent<UVK::NumberComponent>(entity.ActorList["ACT"], std::uint64_t(54));
```
## Accessing components
Now you may ask "But how do we access components?". To access a component you need an `auto&`(auto reference) that is equal to the return value of the GetComponent function
```cpp
template<typename Component>
auto& GetComponent(Actor actor)
```
Here is an example:
```cpp
auto& component = entity.GetComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
std::cout << component.number << std::endl;
```
## Removing components
When you want to remove a component you can use the remove component function
```cpp
template<typename Component>
void RemoveComponent(Actor actor)
```
Here is an example:
```cpp
entity.RemoveComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
```
## Removing actors
If you want to remove actors for some reason or another you can use the destroy actor function
```cpp
void DestroyActor(Actor actor) 
```
Here is an example:
```cpp
entity.DestroyActor(entity.ActorList["ACT"]);
```
# End result
Your main function may look something like this. This showcases all of the functionality showcased in this rundown
```cpp
#include "../Engine/Core/Core.hpp"

int main()
{
	UVK::Entity entity;

	entity.CreateActor("ACT");
	entity.AddComponent<UVK::NumberComponent>(entity.ActorList["ACT"], std::uint64_t(54));
	auto& component = entity.GetComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
	std::cout << component.number << std::endl;
	entity.RemoveComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
	entity.DestroyActor(entity.ActorList["ACT"]);
}
```# Introduction
An ECS(Entity Component System) is the way we organize data in the engine. We use the ECS to sort data by having a game object called and Actor, a Container which holds Actors, a ActorList which is a map that contains the actors associated with their names and Components which are structs containing data the Actor uses. Our ECS is based on [EnTT](https://github.com/skypjack/entt) and is just a light abstraction of it.
# Using the ECS 
## The ActorList
The actor list is just a hashmap containing all of the components. The key is a `const char*` and the value is the actor. The key is the name of the actor and the value is the corresponding actor.
## The container
The container contains all of the actors and also manages components for the actors. It's a private variable of the Entity class and internally all of the functions related to the ECS use it in some way since it is the only way of modifying actors and components 
## Creating our Actor
The ECS has a few functions. To create an Actor you first need to create an object of UVK::Entity. Next use this object to call the 
```cpp
void CreateActor(String name)
``` 
function. The `String` variable is just a typedef of `const char*`. The name parameter will be the name of that actor you are creating. Keep that in mind as you will need it for use in the ActorList. 

Here is an example:
```cpp
UVK::Entity entity;

entity.CreateActor("ACT");
```
Note: the custom types we use are listed in [here]()
## Adding a component to an actor
To add a component to an actor you use
```cpp
template<typename Component, typename...Args>
void AddComponent(Actor actor, Args...args)
```
where the template arguments are the component you want to add and arguments for the component(values for the struct)

Here is an example:
```cpp
entity.AddComponent<UVK::NumberComponent>(entity.ActorList["ACT"], std::uint64_t(54));
```
## Accessing components
Now you may ask "But how do we access components?". To access a component you need an `auto&`(auto reference) that is equal to the return value of the GetComponent function
```cpp
template<typename Component>
auto& GetComponent(Actor actor)
```
Here is an example:
```cpp
auto& component = entity.GetComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
std::cout << component.number << std::endl;
```
## Removing components
When you want to remove a component you can use the remove component function
```cpp
template<typename Component>
void RemoveComponent(Actor actor)
```
Here is an example:
```cpp
entity.RemoveComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
```
## Removing actors
If you want to remove actors for some reason or another you can use the destroy actor function
```cpp
void DestroyActor(Actor actor) 
```
Here is an example:
```cpp
entity.DestroyActor(entity.ActorList["ACT"]);
```
# End result
Your main function may look something like this. This showcases all of the functionality showcased in this rundown
```cpp
#include "../Engine/Core/Core.hpp"

int main()
{
	UVK::Entity entity;

	entity.CreateActor("ACT");
	entity.AddComponent<UVK::NumberComponent>(entity.ActorList["ACT"], std::uint64_t(54));
	auto& component = entity.GetComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
	std::cout << component.number << std::endl;
	entity.RemoveComponent<UVK::NumberComponent>(entity.ActorList["ACT"]);
	entity.DestroyActor(entity.ActorList["ACT"]);
}
```