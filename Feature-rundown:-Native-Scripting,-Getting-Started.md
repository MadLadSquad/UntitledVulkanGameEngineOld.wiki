# Native Scripting 01: Getting Started
## Why native scripting
At the time of writing Untitled Vulkan Game Engine supports native C++ scripting. In the future in a release far far away UntitledScript will be introduced as a module specifically made for scripting the engine. But for now you will have to stick with C++!
## Making our first gameplay class
When you clone the engine you can see the build tool project in the Visual Studio Solution Explorer under the programs folder.
![Example Solution Explorer](https://cdn.discordapp.com/attachments/747210943188041861/776858032272572416/unknown.png)

Right click on this project and click build. 

![](https://cdn.discordapp.com/attachments/747210943188041861/776858538185195540/unknown.png)

The build tool will be compiled to your solution directory in the x64/Release folder. Open the executable!
![](https://cdn.discordapp.com/attachments/747210943188041861/776858967443767326/unknown.png)

When you open this program you will be greeted with this screen

![](https://cdn.discordapp.com/attachments/747210943188041861/776859450966933584/unknown.png)

For this tutorial select 2. Next type in the directory for the files, if you are using the example project given type in "default". Finally set the file name for your actor class. For this tutorial we have called our class "LeActor".
This is an empty actor class. We need to populate it so we will create a log message saying "Hey there" on Tick, a "I started" message on BeginPlay, and an "I ended" message on EndPlay. Your code should look something like this 
```cpp
#include "LeActor.hpp"

UVK::LeActor::LeActor()
{
}

UVK::LeActor::~LeActor()
{
}

void UVK::LeActor::Tick()
{
	LOG("Hey there");
}

void UVK::LeActor::BeginPlay()
{
	LOG("I started");
}

void UVK::LeActor::EndPlay()
{
	LOG("I ended");
}
```
This is all the code you need in the actor for testing the system. If you run our project we can actually see that the functions are not being called though. We need to find a way to call them
## Adding the functions to our main
If you go to your main.cpp file you will be presented with this code
```cpp
#include "../Engine/Renderer/RendererCore.hpp"
#include "Source/LeActor.hpp"
#include <thread>


int main()
{
	
	UVK::Entity entity;
	UVK::GLRenderer renderer;

	entity.CreateActor("AudioCue");
	entity.AddComponent<UVK::AudioComponent>(entity.ActorList["AudioCue"]);
	auto& AudioCue = entity.GetComponent<UVK::AudioComponent>(entity.ActorList["AudioCue"]);
	AudioCue.FileLocation = "Content/Music/untitled.wav";
	AudioCue.SourceName = "YES";

	#ifdef Legacy
		
		auto render = [&]()
		{
			RENDERER_START(renderer)
				
				GAMELOOP_START(renderer)
					
				GAMELOOP_END(renderer)
				
			RENDERER_END(renderer)
		};
		std::thread audioWorker([&]() { AudioCue.PlayAudio(); });
		render();
		
                audioWorker.join();
	#else
		
	#endif
}
```
The problem is that we didn't call our functions in the places we need to call them
1. We need to create an object for our actor so 
```cpp
UVK::Entity entity;
UVK::LeActor leActor;
UVK::GLRenderer renderer;
```
2. We need to call our BeginPlay function after RENDERER_START, Our Tick function after GAMELOOP_START and out EndPlay function after GAMELOOP_END and before RENDERER_END
```cpp
RENDERER_START(renderer)
        leActor.BeginPlay();
	GAMELOOP_START(renderer)
		leActor.Tick();
	GAMELOOP_END(renderer)
	leActor.EndPlay();
RENDERER_END(renderer)
```
Now we will get our desired results.
## End notes 
You now know how to make a simple gameplay class, add functionality to it and using it in our main.cpp file. In the next NativeScripting rundown we will be looking at making entities, adding components and more.