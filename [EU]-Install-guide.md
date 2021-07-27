## Dependencies
### Windows
- Visual Studio
- MSVC
- Mingw/Msys
- A gpu that supports Vulkan 1.2
- CMake
- Git
- GitLFS
### Linux
- make
- gcc compiler that supports C++ 17
- CMake
- Vulkan-Loader and gpu drivers
- A gpu that supports Vulkan 1.2
- Any additional libraries you may need (will be listed if they are the reason the build fails)
## Easy install
### Windows
Run the autosetup scripts
- autosetup.bat for mingw users
- autosetupmsys.bat for msys users

Go into the build directory and run

`cmake .. `

You may also need to include an argument explicitly specifying that you are using Visual Studio

Open the project in Visual Studio, open the SolutionExplorer, right click on the project with your project's name, click set as startup project, set your build as 64bit Release. After that you are going to need to add `--editor` to the run arguments. When you are done you can run the application and the editor will come up.
#### Troubleshooting
Coming soon™️
### Linux
Run the autosetup.sh script, go into the build directory and run

`cmake .. && make -j <your compile jobs>`

if the compilation or generation fails due to a missing library install it trough your package manager and run the command again until it runs successfully
#### Troubleshooting
Coming soon™️
## Complex install
Go to `Engine/ThirdParty/glew/auto` and  compile it then go one directory up and compile it

Go to the root directory and create a file with the name `uvproj.yaml` and populate it. Example
```yaml
name: Game
startup-level: "lvl.yaml"
version: 1.0.0
engine-version: 1.0.0
```

Go to `UVKBuildTool/` make a `build` directory, enter it, run cmake and compile it

Run the program with the `--install` argument

Go to the root directory, make a `build` directory and compile the application

Troubleshooting and all other platform based steps are listed above