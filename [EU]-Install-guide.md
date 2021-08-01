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

- Open the project in Visual Studio
- Open the SolutionExplorer
- Right click on the project with your project's name 
- Click set as startup project
- Set your build as 64bit Release
- Add `--editor` to the run arguments
- Run the application and the editor will come up.
#### Troubleshooting
Coming soon™️
### Linux
Run the autosetup.sh script, go into the build directory and run

`cmake .. && make -j <your compile jobs>`

if the compilation or generation fails due to a missing library install it trough your package manager and run the command again until it runs successfully
#### Troubleshooting
Coming soon™️
## Complex install
- Go to `Engine/ThirdParty/glew/auto`
- Run make
- Go one directory up and run make again
- Go to the root project directory and create a file with the name `uvproj.yaml` and populate it. Example
```yaml
name: Game
startup-level: "lvl.yaml"
version: 1.0.0
engine-version: 1.0.0
```
- Go to `UVKBuildTool/` 
- Create a `build` directory
- Enter it
- Run cmake and compile it
- Run the BuildTool with the `--install` argument
- Go to the root priject directory
- Create a `build` directory and compile the application

Troubleshooting and all other platform based steps are listed above