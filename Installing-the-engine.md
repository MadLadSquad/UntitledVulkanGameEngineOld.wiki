## Before we begin
We are going to be compiling the engine and all of it's dependencies from source because the engine is more like a framework which means that you compile it into your program statically(without using a library(not to be confused with static linking)).

Software that you need:
- cmake
- python3.7
- perl
- gcc/clang (Linux, Mac and BSD)
- mingw32/msys (Windows)
- make (Linux, Mac and BSD)
- mingw32-make/msys-make (Windows)
- MSVC (Windows, also needs to fully support C++17)
- Git and GitLFS

Note for the Windows users: You are going to need MSVC and mingw32/msys. This is because we are going to be compiling a library and a program with make
## Easy installation
Once you have all needed software, download the engine by opening a terminal window, navigating to your desired install location and running 
`git clone https://github.com/MadLadSquad/UntitledVulkanGameEngine.git --recursive`

Adding the engine as a submodule is still work in progress

After you are done downloading the engine, run one of the autosetup scripts:
- For Linux: autosetup.sh
- For ming32-make: autosetup.bat
- For msys-make: autosetupmsys.bat

These scripts will set up everything automatically. After the scripts are done compile your application with whatever you want except mingw32 or msys on Windows.

You are now done installing the engine. You can now to learn about [config files](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Config-files).

# Notes for the Windows users
The info here applies for both complex and easy installations:

1. Before you run the engine, you can get an error saying that OpenAL32.dll wasn't found. To fix this go to your `AppBuildDir/Engine/ThirdParty/openal/Release/` and copy the dll to `AppBuildDir/Release/`
2. When using CMake do keep in mind that Visual Studio builds to `AppBuildDir/Release/`, which means 2 things
    1. All libraries like OpenAL32.lib go there
    2. When running the app by itself your app's directory is going to be `AppBuildDir/Release/`, however launching a local windows debugger chdirs us to `AppBuildDir/`
3. GLEW has a similar problem to OpenAL. To fix it copy the glew32.dll from `AppBuildDir/../Engine/ThirdParty/vulkan` to `AppBuildDir/Release/`
4. You might also encounter that you are linking with the msys version of GLEW, you can stop that by going to `your-msys-path/bin/` and deleting glew32.dll
## Complex install
### Before we begin
Download the engine using `git clone https://github.com/MadLadSquad/UntitledVulkanGameEngine.git --recursive`

We are going to be defining the word `AppBuildDir` as the directory under the root engine directory where the executable is created
### Compiling glew
Go to `AppBuildDir/../Engine/ThirdParty/ glew/auto` and run `make/mingw32-make`. After that go one directory back and run it again.
### Creating a project
Under `AppBuildDir/../` create a new file called `uvproj.yaml`. This is our project file, about which you can read [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Config-files).
### Generating files
After that go to `AppBuildDir/../UVKBuildTool/` and run `mkdir build && cd build && cmake .. -G "Unix Makefiles"` after that run `mingw32-make/make` and `./UVKBuildTool --generate`. After that go to `AppBuildDir/../UVKShaderCompiler/`, make a build directory, enter it and compile the UVKShaderCompiler
### Running the engine
Go to `AppBuildDir/`, run `cmake .. -G "<Whatever project file you are using as long as it doesn't use mingw32-make/msys-make>"`

After that you can compile the engine and move on to using [config files](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Config-files) or looking at a [guide to the editor](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Guide-To-the-Editor).