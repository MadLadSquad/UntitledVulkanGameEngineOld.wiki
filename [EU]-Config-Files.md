## Window
The `Window.yaml` file is located under `Config/Settings/` and contains settings about the current window
```yaml
image: Engine/icon.png
width: 800
height: 600
fullscreen: false
window-name: Untitled Vulkan Game Engine Editor
```
If the field `fullscreen` is set to `true`, the `width` and `height` fields have to match 
## Renderer
The renderer config file is stored under the `Config/Setting/Renderer.yaml` file. Here is an example
```yaml
vulkan: false
theme: theme
v-sync: false
v-sync-immediate: true
max-saved-transactions: 100
filesystem-file-padding: 20.0
filesystem-file-thumbnail-size: 50.0
filesystem-using-previews: true
filesystem-max-preview-files: 64
```
1. The `theme` field determines the theme file location counted from `Config/Settings/`
2. The `v-sync` field enables/disables v-sync
3. The `v-sync-immediate` field changes the vulkan presentation mode to FIFO Relaxed
4. The `max-saved-transactions` field specifies the max stored number of transactions
5. The remaining filesystem settings manage the looks of the filesystem
## Themes
For themes look [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BU%5D-Themes)
# Project file
For the project file(uvproj.yaml) look [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BEU%5D-The-project-file(uvproj.yaml))