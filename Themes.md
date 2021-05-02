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
### Colour values
In this section we are going to set up our colour values. Colour values are stored in a yaml sequence of 4 elements

TODO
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