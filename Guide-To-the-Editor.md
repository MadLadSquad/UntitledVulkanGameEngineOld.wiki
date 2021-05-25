# The editor
This is an example editor layout
![Editor](https://cdn.discordapp.com/attachments/785618029647364116/844800416155959296/unknown.png)
## Editor Viewport
At the center of the image above is the editor viewport, which you can use to edit your scene. 

Holding the `Right Mouse Button` will allow you to look around. 

To move the editor camera you need to hold the `Right Mouse Button` and press `W`, `A`, `S` or `D`. Pressing `Right Mouse Button` and scrolling will move zoom the camera in and out. 

Pressing `Left CTRL` and `Q`, `W`, `E` or `R` will enable gizmos if an entity with a mesh component is selected, `Q` will hide the gizmos, `W` will show a transformation gizmo, `E` will show a rotation gizmo, `R` will show a scale gizmo. Pressing `Left CTRL` while interacting with the gizmo will make it snap to grid.

One last thing to note is that all of these keybinds are layout independent, which means that on a different layout the physical key will be the same.
## Toolbar
At the top of the window you can see a toolbar with the menus, "File", "Edit", "View" and "More".
### File
Under the "File" menu you can see the following options:
- Save Level - Saves Level from a name and a save location
- New Level - Creates a new level
- Open Level - Opens a level from a location
- New File - Creates a source file from a location
- Regenerate files - Regenerates the generated files
- Exit - Exits the engine
### Edit
The edit options are still not done but will be noted here
- Undo
- Redo
- Undo History
### View
In the view option you can select or deselect which windows will be closed
### More
Under the more option you can see
- Help - shows links to the github repository, to the documentation and to the discord server
- About us - shows information such as the project name, version, engine version and information about MadLad Squad
## Filesystem
The filesystem widget shows the files and directories on your system. It starts from your program's root directory. The following prefixes mark different files
- [DIR] - directory
- [SND] - sound files
- [IMG] - image files
- [3D] - 3D model files
- [SHADER] - Shader Files
- [SCRIPT] - Script Files

Clicking a single time on any file copies the directory filepath which makes it easy to insert into any path text field. Double clicking on a directory opens it
## Statistics
The statistics widget shows different stats. WARNING!!! Due to low performance in the statistics widget it is disabled by default and is not recommended to be enabled all the time. 
- The first text field shows the framerate and frametime in milliseconds
- The 2 charts after that show the framerate and frametime as a chart
- The pie chart shows the time to load the editor and the latest level
## Memory Editor
In the memory editor you can open any binary file, open it and edit it. It functions like any other hex editor
## Terminal Emulator
The terminal emulator widget is a terminal as a widget in the editor
## Toolbar 2
The second toolbar for now just has the play button which runs the game in standalone mode without the editor
## Scene Hierarchy
The scene hierarchy lists all entities in the level and has buttons to add and remove entities
## World Settings
Settings about the current level
- Level name
- Background colour
- Ambient colour
## Details panel 
Lists all settings about an entity selected from the Scene Hierarchy. It has buttons to remove and add components