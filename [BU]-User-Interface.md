> Disclaimer: This is a beta feature since it currently supports 50% of it's feature-set

# Native
Because the engine is at an early stage we only support direct ImGui calls

# ImGui
## Quick introduction
Dear ImGui is an immediate mode GUI library. It, being an immediate mode library means that, any UI built with it will be destroyed and rebuilt every frame. 

This makes the library very easy to use since you don't have to struggle with controlling complex states like you do in a retained mode GUI. 

It is also more productive, since all calls to ImGui are compiled into the source code, and therefore you can develop the backend and frontend side by side without having to switch between a config file for your scaffold, and the source code for editing the backend.

Since we don't have a native GUI solution you are going to need to learn the library by yourself to advance forward

## Creating a widget
### Local static
Local static variables are variables, local to a function, that have a persistent state across function calls. A great example is this code snippet
```cpp
for (auto i = 0; i < 10; i++)
{
    static bool bFirst = false;
    if (!bFirst)
    {
        std::cout << "This is the first iteration" << std::endl;
        bFirst = true;
    }
}
```
Here the message will be printed only once, since the boolean's state is persistent across function calls

This feature of the language is going to be used a lot for the UI since it gets rebuilt every frame

### Adding an event
You can use the `UI::addEventImGui` with a function pointer/lambda as an argument to add a UI event. In the example below we are using `beginPlay` event of a `ScriptableObject` class to add the UI event, however, it should be noted that any gameplay class will do.
```cpp
UI::addEventImGui([=](){
    ImGui::Text("Hello, World %d!", 10);
});
```
Now that you know how to add events, it's up to you to learn Dear ImGui and use it in your project!