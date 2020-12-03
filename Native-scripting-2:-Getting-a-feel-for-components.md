# Getting a feel for components
In this part of the native scripting guide, we will be talking about creating actors and components inside our gameplay class. This should be a good guide for anybody looking forward to using the ECS(Entity Component System). This guide expands on the concepts we have learnt in the [ECS Feature rundown](https://github.com/MadLadSquad/UntitledVulkanGameEngine-2.0/wiki/Feature-rundown:-ECS(Entity-Component-System)). With that our of the way, let's get going!
## The ECS and Components
As listed in the ECS feature rundown, components are structs that contain data that will need to be filled to access functionality. If you want some type of "physical" functionality i.e. having a 3D model, audio, etc. we probably have a component for it. Most components work the same but in this guide we will be showcasing 2 types of using a component and showcasing how to use them in your gameplay class.
## Testcase 1: MeshComponent
From the last native scripting tutorial we created a gameplay class called "LeActor". Inside we have: a constructor, begin, tick and end functions. In the last guide we just used a log message to check how our system works. Now let's turn this actor into a game object.
### Adding the mesh component
#### BeginPlay function
In your BeginPlay function you will need to create 2 arrays of numbers, one ints(indices), one floats(vertices). We will use them to generate a 3D model. We use raw data here for debugging purposes in production you would obviously want to use 3D models coupled with asset references.
```cpp
uint32_t indices[] = {
	0, 3, 1,
	1, 3, 2,
	2, 3, 0,
	0, 1, 2
};

float vertices[] = {
	-1.0f, -1.0f, 0.0f,
	0.0f, -1.0f, 1.0f,
	1.0f, -1.0f, 0.0f,
	0.0f, 1.0f, 0.0f
};
``` 
This will create a pyramid shape. Next you need to create your entity, we will create one called "TestMesh" with a MeshComponentRaw attached to it.
```cpp
entity.CreateActor("TestMesh");
entity.AddComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
auto& act = entity.GetComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
```
Next we need to create a mesh and a shader. To create a mesh we use the CreateMesh function where we specify the vertex and index arrays as well as the number of vertices and indices. To create a shader we need to call the CreateShader function where we specify the location to the vertex and fragment shaders.
```cpp
act.CreateMesh(vertices, indices, 12, 12);
act.CreateShader("Content/Shaders/VertexShader.glsl", "Content/Shaders/FragmentShader.glsl");
```
Your begin play will now look something close to this:
```cpp
void UVK::LeActor::BeginPlay()
{
	entity.CreateActor("TestMesh");
	entity.AddComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
	auto& act = entity.GetComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);

	uint32_t indices[] = {
		0, 3, 1,
		1, 3, 2,
		2, 3, 0,
		0, 1, 2
	};

	float vertices[] = {
		-1.0f, -1.0f, 0.0f,
		0.0f, -1.0f, 1.0f,
		1.0f, -1.0f, 0.0f,
		0.0f, 1.0f, 0.0f
	};

	act.CreateMesh(vertices, indices, 12, 12);
	act.CreateShader("Content/Shaders/VertexShader.glsl", "Content/Shaders/FragmentShader.glsl");
}
```
#### Tick function
To render our mesh it needs to be in the game loop. For that purpose we need to put the rendering code in the Tick function. First we need a reference to the mesh component, then we need to use our shader with the UseShader function, next we need to create a variable model of type Model and set a transform for it, finally we need to render the model. This can be achieved in these 6 lines of code
```cpp
auto& act = entity.GetComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
act.UseShader();
Model model(1.0f);
model = translate(model, FVector(0.0f, 0.0f, -2.5f));
model = scale(model, FVector(0.4f, 0.4f, 1.0f));
act.Render(model);
```
Using this model variable we can set translation, scale and rotation for the mesh component using an FVector(Vector3). Finally we render everything using the Render function. 
#### EndPlay function
The final step is to clean up and free our memory. This can be done in the EndPlay function like this: We get a reference to the entity and we call the CleanUp function
```cpp
auto& act = entity.GetComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
act.CleanUp();
```
#### End result
Your actor class should now look like this 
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
	auto& act = entity.GetComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
	act.UseShader();
	Model model(1.0f);
	model = translate(model, FVector(0.0f, 0.0f, -2.5f));
	model = scale(model, FVector(0.4f, 0.4f, 1.0f));
	act.Render(model);
}

void UVK::LeActor::BeginPlay()
{
	entity.CreateActor("TestMesh");
	entity.AddComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
	auto& act = entity.GetComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
	uint32_t indices[] = {
		0, 3, 1,
		1, 3, 2,
		2, 3, 0,
		0, 1, 2
	};
	float vertices[] = {
		-1.0f, -1.0f, 0.0f,
		0.0f, -1.0f, 1.0f,
		1.0f, -1.0f, 0.0f,
		0.0f, 1.0f, 0.0f
	};
	act.CreateMesh(vertices, indices, 12, 12);
	act.CreateShader("Content/Shaders/VertexShader.glsl", "Content/Shaders/FragmentShader.glsl");
}

void UVK::LeActor::EndPlay()
{
	auto& act = entity.GetComponent<UVK::MeshComponentRaw>(entity.ActorList["TestMesh"]);
	act.CleanUp();
}
```
With this you can now run your game and you will see our mesh component displaying on the screen![](https://cdn.discordapp.com/attachments/747210943188041861/779121508039000084/unknown.png)
## Testcase 2: Audio component
Here we will be showcasing how the audio component has a different setup to the mesh component
### Creating the actor and adding the component
We start by creating an actor, adding the Audio component and getting a reference to that component
```cpp
entity.CreateActor("AudioCue");
entity.AddComponent<UVK::AudioComponent>(entity.ActorList["AudioCue"]);
auto& AudioCue = entity.GetComponent<UVK::AudioComponent>(entity.ActorList["AudioCue"]);
```
Then we need to set the file location so we write SetFileLocation and then play the audio
```cpp
AudioCue.SetFileLocation("Content/Music/untitled.wav");
AudioCue.PlayAudio();
```
The only thing we need to do after that is free up our memory so we call the DeleteAudio function after our game loop. 
```cpp
auto render = [&]()
{
	RENDERER_START(renderer)
		leActor.BeginPlay();
		GAMELOOP_START(renderer)
			leActor.Tick();
		GAMELOOP_END(renderer)
	leActor.EndPlay();
	RENDERER_END(renderer)
};

render();

AudioCue.DeleteAudio();
```
## End notes
With that we have 2 actors, with 2 different components. By now you should understand the ECS a little bit more and know how and when to use components. As always you can visit the reference in case there is a component you need to use but don't know how to set up.