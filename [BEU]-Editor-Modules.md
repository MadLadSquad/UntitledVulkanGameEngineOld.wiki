> Feature currently in beta due to it being only available for use with dear imgui

Editor modules are a way to extend the editor with custom tools
## Module types
There are 4 types of modules
- Details Panel
- Tools
- Independent
- Top Bar

These modules are rendered using function pointers/lambdas containing calls to dear imgui
- Details panel - requires a pointer to an actor as an argument
- Tools - requires a tool flag as an argument
- Independent - requires an info struct as an argument
- Top bar - takes nothing as an argument
## Rendering
Details panel module creation
```cpp
EditorModules::addDetailsPanelModule([](Actor* actor){ ImGui::Text("Hello, World!"); });
```
Tools module creation
```cpp
EditorModules::addToolsModule([](const UVK::CurrentToolType& currentToolType){ ImGui::Text("Hello, World!"); });
```
Top bar module creation
```cpp
EditorModules::addTopBar([](){ ImGui::Text("Hello, World!"); });
```
Independent module creation
```cpp
IndependentModuleData data =
{
    .bEnabled = true,
    .func = [](const char* name, bool& bShow)
    {
        ImGui::Begin(name, &bShow);
        ImGui::Text("Hello, World!");
        ImGui::End();
    },
    .name = "Testing module"
};
EditorModules::addIndependentModule(data);
```
## Usage
You can now create a module but you need to put that creation code somewhere. There is a designated function for that very purpose in the game instance called `onEventInitEditorModules`
#### Details panel
The details panel module type takes a pointer to an actor. This pointer can be used to check for components
#### Independent module
The independent module function takes a name and an enabled boolean. The name is responsible for the name of the window, the enabled boolean is for enabling/disabling the window. Independent modules are listed under the view tab in the title bar and can be enabled/disabled from there. 
#### Tools module
The tools module takes an enum for the current tools module type. Due to the fact that the tools widget contains 3 views
- Terrain editor
- Object
- Custom

the enum can be used to check if the current active view is one of the three
## Useful tools
The engine comes with 2 additional dear imgui libraries
- ImGuizmo - a gizmo for imgui
- ImPlot - a library to display statistics using imgui

You can learn those 2 libraries and use them in your widgets to display statistics or to have different types of controls