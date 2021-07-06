The engine uses different config files for things like window settings and renderer configuration
## Files
### uvproj.yaml
The uvproj.yaml file is the main project configuration file. It is used by the [UVKBuildTool](https://github.com/MadLadSquad/UVKBuildTool) about which you can learn about [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/UVKBuildTool). The build tool is used to generate files such as your main.cpp, StartupLevel.hpp/.cpp and the Game.hpp. It contains:
- name: the name of your project and executable
- startup-level: the location of the first level that loads when the application is opened
- startup-level-exists: used to prevent the build tool from overriding your StartupLevel changes
- version: application version
- engine-version: engine version

Example:
```yaml
name: Game
startup-level: "Levels/MainMenu.yaml"
startup-level-exists: true
version: 1.0.0
engine-version: 1.0.0
```
### Config/Settings/Window.yaml
The window config contains information about the user's window. The file contains:
- image: location for the window icon
- width: width of the window as an integer of pixels
- height: height of the window as an integer of pixels
- fullscreen: bool used for enabling/disabling fullscreen mode
- window-name: string for the name of the window

Example:
```yaml
image: "../Content/Engine/icon.png"
width: 1360
height: 768
fullscreen: false
window-name: "Untitled Vulkan Game Engine Editor"
```
### Config/Settings/Renderer.yaml
The renderer config file. The file contains:
- vulkan: a bool to know if vulkan is enabled
- theme: the config file path

Example: 
```yaml
vulkan: false
theme: "Theme.yaml"
```
### Theme configs
A theme config is a file that specifies styling for the editor. The location for the theme file is specified in `build/Config/Settings/Renderer.yaml`

Theme configs have are documented in [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Themes).
### Key configs
Key configs are files that store information related to Input Actions. There are 2 of those files:
- Config/Engine/EditorKeybinds.yaml
- Config/Engine/GameKeybinds.yaml

These keybinds can be modified using the editor or by hand in the config file