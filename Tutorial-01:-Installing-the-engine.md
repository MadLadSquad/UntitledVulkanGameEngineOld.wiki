# Prerequisites
To install and use the engine you will need some software. Hardware wise you will need an OpenGL3 and up and Vulkan 1.2 and up compatible GPU. With that out of the way let's begin!
## CMake
To build the UntitledVulkanGameEngine you are going to need CMake, which is a program that generates project files for different platforms and IDEs
## Git 
We recommend installing git. Navigate to git's page and download git. Go through the installer, the default configuration will suit us well but you can still modify it however you like
## Git LFS 
This repository stores binary files which means that we are using a system called Git LFS(Git Large File Storage). Go to the git lfs webpage and download it. If you are using a Git GUI client in most cases you won't have to worry about LFS but if you are not you will need to use the command line
## Windows prerequisites
Along with the software listed above you are also going to need make which means that you are going to need MinGW which is a collection of GNU tools ported to Windows. You also need to add the MinGW bin folder to your "path" environment variable. Note that for some reason if you are only using MinGW, OpenAL won't work so we have left it disabled in the CMakeLists.txt file
## Linux prerequisites
On Linux you are going to need GNU GCC and GNU Make as well as the software listed above. Different distros come with different packages installed and for some(like ubuntu) the engine will not compile if you have not installed all X11 dev packages so make sure X11 developer packages are installed
# Downloading the project
Now that everything has been set up you can download the project. Open you git terminal and type in `git clone https://github.com/Madman10K/UntitledVulkanGameEngine.git --recursive` this will clone the repository to a folder. Next you need to download the VulkanSDK from [here](https://vulkan.lunarg.com/sdk/home) selecting the `1.2.154.1` version. Finally cut the contents of the folder named after the SDK version and paste it in it's place.
## Creating a project 
Open the root folder and you will see that there is only an engine folder and some files from git. This means that we need to create a project. We recommend using this sample project from us which only contains 2 source files and a fully configured uvproj.yaml file. You can easily add it by doing `git clone https://github.com/MadLadSquad/UVKSampleProject.git .`
## Running code
### Windows with Visual Studio
If you are using Visual Studio open the folder containing the CMakeLists.txt file in Visual Studio rather than generating a solution
### Windows/Linux with CLion
If you are using CLion open the folder containing the CMakeLists.txt with it.
### Anything else
Open CMake and generate your project files for your given System or IDE. 
## Modifying our project files
Next you are going to need to modify your uvproj.yaml in the game folder. By default it would look like this:
```yaml
name: Game
renderer-subsystem: Legacy
version: 1.0.0
engine-version: 1.2.0
production: false
```
Changing the `renderer-subsystem` object to Modern will change the graphics API to Vulkan. Next you need to go into this directory: `Engine/ThirdParty/glew/auto`. Here we need to make out glew to do this on Windows you use the command `mingw32-make` and on Linux you use the command `make`. After that you need to go to `Engine/ThirdParty/glew` and use the same commands here. Now that we have got everything set up we can now generate our files.
## Generating files
Generated files are important for the functioning of the game project. To generate those files go to the BuildTool folder and compile it with cmake then run the application. A Game.hpp file will appear in your game's source directory. We will include this in every gameplay class in the later tutorials.
## Building our engine
### Windows with Visual Studio
When you have the folder opened in the IDE you need to right click on the CMakeLists.txt file and select it as startup then click on the green button at the top labeled start
### CLion
When you have the folder opened in the IDE click on the green triangle to start the engine
### Anything else
Create a build folder, enter it and open a terminal there. In the terminal type in `cmake ..` and wait for CMake to generate the project file. After that on windows type in `mingw32-make` and on linux `make` to compile and build the engine. After that an application should show up with the name UVKGame. This is our engine ready to be opened
## End notes
And you are done, you can now use your engine. We recommend learning how the uvkproj.yaml file works [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Feature-Rundown:-Understanding-the-uvproj.yaml-file) or diving into [native scripting](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Feature-rundown:-Native-Scripting,-Getting-Started)