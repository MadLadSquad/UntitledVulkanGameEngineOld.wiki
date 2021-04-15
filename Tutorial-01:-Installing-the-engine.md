# Prerequisites
First, we need to talk about operating systems. This engine is tested primarily on Linux and Windows but because we use a lot of cross-platform libraries our code may compile on more systems. Here is a table of how sure we are that it's going to run without a problem
- Linux - perfect experience because we develop the engine on it
- Windows - Only works on MSVC but you are going to need MinGW for compiling GLEW
- FreeBSD - Works without problems
- MacOS - Runs with OpenGL but Vulkan doesn't due to Apple not implementing a Vulkan loader as they want all of their developers to develop on Metal, however an update with MoltenVK(a conversion layer between Metal and Vulkan) is en route soon.

To install and use the engine you are going to need 
- CMake
- git 
- git LFS 
- MinGW(Windows) - used to compile GLEW. If you don't want to compile GLEW download the precompiled binaries on the GLEW website
- Visual Studio/MSVC(Windows)
- GNU Make(Linux) 
- X11 dev packages and Mesa drivers(Ubuntu and similar) 
- Vulkan loader(Linux)
- Python3.7(on windows you can download it by opening this link: `ms-windows-store://pdp/?productid=9NJ46SX7X90P`)

Hardware-wise you will need an OpenGL3 and up, and a Vulkan 1.2 and up compatible GPU. With that out of the way let's begin!
# Downloading the project
Open your terminal and type in `git clone https://github.com/Madman10K/UntitledVulkanGameEngine.git --recursive`. This will clone the repository to a folder of your choice and will download the dependencies for the engine.
## Before we begin
Want to skip all configuration steps for Linux or Windows? Go to the root of the engine and run `sh autosetup.sh` on Linux or for Windows compilation with `mingw32-make` use `./autosetup.bat`, for MSYS make use `./autosetupmsys.bat`. After the script is finished go to [this paragraph](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Tutorial-01:-Installing-the-engine#building-the-engine).
## Creating a project 
Now we need to create a project. We recommend using this sample project from us which only contains 2 source files and a fully configured uvproj.yaml file. You can easily add it by doing `git clone https://github.com/MadLadSquad/UVKSampleProject.git .`
## Running code
### Configuring GLEW
#### Any good Linux distro and MacOS
Almost all Linux distros come with a package for glew so try installing it from the package manager/homebrew
#### Windows
On windows, you are going to need to compile glew yourself. Go to the `Engine/ThirdParty/glew/auto` and type in `mingw32-make` then go back one directory and type in `mingw32-make install` which will create the headers and libraries needed for linking with glew. If for any reason glew doesn't compile keep in mind that you can always use a precompiled library but compiling it from scratch is prefered
### Modifying our project files
Next, you are going to need to modify your uvproj.yaml in the game folder. By default it would look like this:
```yaml
name: Game
startup-level: "lvl.yaml"
startup-level-exists: false
version: 1.0.0
engine-version: 1.0.0
```
You can learn more about it [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Feature-Rundown:-Understanding-the-uvproj.yaml-file)

One note before you go. After you have generated your level class and main.cpp you need to set `startup-level-exist` to true in order to not get your changes removed from the startup level class when you regenerate your files.
### Generating files
The engine functions on generated files that are created by the build tool. To generate them navigate to the `UVKBuildTool` folder, create a directory called "build", enter it and open a terminal. In the terminal type in `cmake .. -G "Unix Makefiles"`, `make` or `mingw32-make` and do `./UVKBuildTool --generate`. This will generate a CMakeLists.txt and a Game.hpp file for your game. It is important that you use MinGW to compile the build tool as Visual Studio leaves a blank application name for some reason and your generated CMakeLists.txt file will not work!
## Building the engine
### Windows with Visual Studio
Create a folder called `build` and inside of it run `cmake ..` then open the  Visual Studio solution that has been generated. Due to using CMake, there is a problem where running a program through the play button on VS will use the build folder as the root of the program, however, if you run the program executable in `build/<Configuration>/` manually the root directory is going to be where the .exe is.
### CLion
When you have the folder opened in the IDE click on the green triangle to start the engine. It is important you use MSVC as your compiler on windows
### Make
Create a build folder, enter it and open a terminal there. In the terminal type in `cmake ..` and wait for CMake to generate the project file. Use `make` to compile and build the engine. After that, an application should show up with the name Game. This is our engine ready to be opened. Note that using `make` or `mingw32-make` on Windows will not work, the engine compiles but your Audio and Parts of the editor are disabled.
### Anything else
We do not guarantee that any other project type is going to work but as long as it doesn't use mingw on windows it should be fine
## Before you run
Before we can run the engine we need to add our config files. You can learn about the config files in [this tutorial](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Config-files).
## End Notes
And you are done, you can now use your engine. We recommend learning how uvkproj.yaml file works [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Understanding-the-uvproj.yaml-file) or diving into [native scripting](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Native-scripting-1:-understanding-the-theory)