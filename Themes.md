A theme is a config file that applies custom styling to the editor. It configures things such as:
- Editor colours
- Custom fonts
- Font sizes
- Window rounding
## How to add a theme
As said in the [config files]() article the location for a theme file is set in `Config/Settings/Renderer.yaml` under the `theme` field.

To create a new theme create a file called "Dark.yaml" in `Content/Settings/`, then change the Renderer.yaml file to set the right location of our theme
```yaml
vulkan: false
theme: "Config/Settings/Dark.yaml"
```
## Making the theme
Themes can be made by modifying the config file by hand or by using the editor theme designer
### Colour values
Colour values are stored in a yaml sequence of 4 elements. You can play around with the full example below and create your own custom theme.
```yaml
textCol: [1.0, 1.0, 1.0, 1.0]
windowBg: [0.1, 0.1, 0.1, 1.0]
header: [0.2, 0.2, 0.2, 1.0] 
headerHovered: [0.3, 0.3, 0.3, 1.0]
headerActive: [0.15, 0.15, 0.15, 1.0]
button: [0.2, 0.2, 0.2, 1.0] 
buttonHovered: [0.3, 0.3, 0.3, 1.0]
buttonActive: [0.15, 0.15, 0.15, 1.0]
frame: [0.2, 0.2, 0.2, 1.0]
frameHovered: [0.3, 0.3, 0.3, 1.0]
frameActive: [0.15, 0.15, 0.15, 1.0]
tab: [0.15, 0.15, 0.15, 1.0]
tabHovered: [0.4, 0.4, 0.4, 1.0]
tabActive: [0.3, 0.3, 0.3, 1.0]
tabUnfocused: [0.15, 0.15, 0.15, 1.0]
tabUnfocusedActive: [0.2, 0.2, 0.2, 1.0]
titleBg: [0.15, 0.15, 0.15, 1.0]
titleBgCollapsed: [0.95, 0.15, 0.95, 1.0]
titleBgActive: [0.15, 0.15, 0.15, 1.0]
menubarBg: [0.01, 0.01, 0.01, 1.0]
```
### Fonts
Sometimes you might want to change the font you are using. The `font` field is the location of a ttf font as a string. The `font-size` is an integer controlling the font size. Example:
```yaml
font: "JetBrainsMono.ttf"
font-size: 16
```
### Window rounding
The last setting is window rounding which is a float defining how rounded the edges of windows appear. For example:
```yaml
window-rounding: 0.5
```