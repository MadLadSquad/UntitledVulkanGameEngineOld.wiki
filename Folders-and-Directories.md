This is a quick guide to folders and directories we use in the engine!
## root/AppBuildDir
In the AppBuildDir you should store local stuff like editor settings, colour themes, renderer settings and window settings.
## Root engine directory
This directory stores the AppBuildDir, as well as the `uvproj.yaml` file, the `main.cpp` file, the `Content`, `Source` and `Engine` folders
## root/Content
In the Content folder you should store various game assets. There is already an `Engine` folder inside of it which stores images and other resource the editor needs, as well as the Vulkan Shader Cache.
## root/Engine
This is the directory where engine code is stored. DO NOT touch if you are not an engine developer
## root/Source
This is the directory where you would store your game's scripts
## root/Generated
Stores generated files including the entry point, actor list and build def files
## root/Exported
Stores the binary you exported for production