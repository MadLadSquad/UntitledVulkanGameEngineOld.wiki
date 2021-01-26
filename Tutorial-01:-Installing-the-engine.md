# Prerequisites
First, we need to talk about operating systems. This engine is tested primarily on Linux and Windows but because we use a lot of cross-platform libraries our code may compile on more systems. Here is a table of how sure we are that it's going to run without a problem
- Linux(perfect experience because we develop the engine on it)
- Windows - Doesn't work with MinGW or MSVC due to the following reasons: 
  - MSVC reports segmentation faults for pointers which work without problems anywhere else
  - MSVC has problems with yaml-cpp when opening a configuration files
  - MinGW doesn't support std::mutex and other parts of the standard threading library
  - MinGW doesn't support std::filesystem, making the editor not functional
- FreeBSD - Works without problems
- MacOS - Runs with OpenGL but Vulkan doesn't due to Apple not implementing a Vulkan loader as they want all of their developers to develop on Metal, however an update with MoltenVK(a conversion layer between Metal and Vulkan) is en route soon.

To install and use the engine you are going to need 
- CMake
- git 
- git LFS 
- MinGW(Windows) - windows currently doesn't work
- GNU Make(Linux) 
- X11 dev packages and Mesa drivers(Ubuntu and similar) 
- Vulkan loader(Linux)

Hardware-wise you will need an OpenGL3 and up, and a Vulkan 1.2 and up compatible GPU. With that out of the way let's begin!
# Downloading the project
Open your terminal and type in `git clone https://github.com/Madman10K/UntitledVulkanGameEngine.git --recursive`. This will clone the repository to a folder of your choise and will download the dependencies for the engine
## Creating a project 
Now we need to create a project. We recommend using this sample project from us which only contains 2 source files and a fully configured uvproj.yaml file. You can easily add it by doing `git clone https://github.com/MadLadSquad/UVKSampleProject.git .`
## Running code
### Configuring GLEW
#### Any good linux distro and MacOS
Almost all linux distros come with a package for glew so try installing it from the package manager/homebrew
#### Windows
On windows you are going to need to compile glew yourself. Go to the `Engine/ThirdParty/glew/auto` and type in `mingw32-make` then go back one directory and type in `mingw32-make install` which will create the headers and libraries needed for linking with glew. If for any reason glew doesn't compile keep in mind that you can always use a precompiled library but compiling it from scratch is prefered
### Modifying our project files
Next, you are going to need to modify your uvproj.yaml in the game folder. By default it would look like this:
```yaml
name: Game
renderer-subsystem: Legacy
version: 1.0.0
engine-version: 1.2.0
production: false
```
You can learn more about it [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Feature-Rundown:-Understanding-the-uvproj.yaml-file)
### Generating files
The engine functions on generated files that are created by the build tool. To generate them navigate to the `UVKBuildTool` folder, create a directory called "build", enter it and open a terminal. In the terminal type in `cmake ..` and do `./UVKBuildTool --generate`. This will generate a CMakeLists.txt and a Game.hpp file for your game.
### Windows with Visual Studio - Windows currently doesn't work
If you are using Visual Studio, open the folder containing the CMakeLists.txt file in it, rather than generating a solution
### Windows/Linux with CLion - Windows currently doesn't work
If you are using CLion, open the folder containing the CMakeLists.txt with it.
### Anything else
Open CMake and generate your project files for your given System or IDE. 
## Building our engine
### Windows with Visual Studio - Windows currently doesn't work
When you have the folder opened in the IDE you need to right-click on the CMakeLists.txt file and select it as a startup configuration, then click on the green button at the top labelled start.
### CLion
When you have the folder opened in the IDE click on the green triangle to start the engine
### Anything else
Create a build folder, enter it and open a terminal there. In the terminal type in `cmake ..` and wait for CMake to generate the project file. After that on windows type in `mingw32-make` and on Linux `make` to compile and build the engine. After that, an application should show up with the name UVKGame. This is our engine ready to be opened
## End Notes
And you are done, you can now use your engine. We recommend learning how uvkproj.yaml file works [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Feature-Rundown:-Understanding-the-uvproj.yaml-file) or diving into [native scripting](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Feature-rundown:-Native-Scripting,-Getting-Started)