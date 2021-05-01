The engine uses different config files for things like window settings and renderer configuration
## Location
These config files are located under your build directory in a folder called Config. This is to ensure that user specific configs don't get added to a commit
## Files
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
A theme config is a file that specifies styling for the editor. The location for the theme file is specified in `Config/Settings/Renderer.yaml`

Theme configs have are documented in the [here]().