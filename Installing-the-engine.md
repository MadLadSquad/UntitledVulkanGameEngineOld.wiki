## Before we begin
We are going to be compiling the engine and all of it's dependencies from source because the engine is more like a framework which means that you compile it into your program statically(without using a library(not to be confused with static linking)).

Software that you need:
- cmake
- python3.7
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
## Complex install
### Before we begin
Download the engine using `git clone https://github.com/MadLadSquad/UntitledVulkanGameEngine.git --recursive`

We are going to be defining the word `AppBuildDir` as the directory under the root engine directory where the executable is created. Our root directory looks like this:
```
$ ls
build/ <---- This is our AppBuildDir
Content
Engine/
...
...
...
```
### Compiling glew
Go to `AppBuildDir/../Engine/ThirdParty/ glew/auto` and run `make/mingw32-make`. After that go one directory back and run it again.
### Creating a project
Under `AppBuildDir/../` create a new file called `uvproj.yaml`. This is our project file, about which you can read [here](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Config-files).
### Generating files
After that go to `AppBuildDir/../UVKBuildTool/` and run `mkdir build && cd build && cmake .. -G "Unix Makefiles"` after that run `mingw32-make/make` and `./UVKBuildTool --generate`
### Running the engine
Go to `AppBuildDir/`, run `cmake .. -G "<Whatever project file you are using as long as it doesn't use mingw32-make/msys-make>"`

After that you can compile the engine and move on to using [config files](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Config-files) or looking at a [guide to the editor](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/Guide-To-the-Editor).