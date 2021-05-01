## Before we begin
We are going to be compiling the engine and all of it's dependencies from source because the engine is more like a framework which means that you compile it into your program statically(without using a library(not to be confused with static linking)).

Software that you need:
- cmake
- python3.7 (use the one in the Windows store)
- gcc/clang (Linux and Mac)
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
## Complex install
TODO