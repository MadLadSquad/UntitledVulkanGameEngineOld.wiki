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
## Automated install
1. Clone the engine using `git`: `git clone https://github.com/MadLadSquad/UntitledVulkanGameEngine.git --recursive`
2. Rename the folder containing the engine to your project's name
3. Enter the folder where you cloned
4. Run `autosetup.bat` for Windows and `autosetup.sh` for Unix OSes
5. Wait for everything to build
6. Create a `build` folder inside your root project folder
7. Enter the `build` folder and run `cmake ..`
   - For Windows use `Visual Studio` for generation
   - For anything else make sure you are using `gcc`
8. Compile your project
9. Run the editor by running `Game` with the `--editor` argument
10. Rename your project
    1. Edit the `uvproj.yaml` file in your root project directory, it should look something like this:
    ```yaml
    name: Game
    startup-level: tst
    version: 1.0.0
    engine-version: 1.0.0
    ```
    2. Change the name field to your project's name and save the file
    3. Go to the folder `UVKBuildTool/build/` and run the `UVKBuildTool` with the `--install` argument
    4. Go to the build directory in your root project directory
    5. Run `cmake ..` like in the previous step
    6. Compile and run your application like before
## Troubleshooting
Coming soon!
## Manual install
Coming soon!