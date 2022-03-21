## Dependencies
### Windows
- Visual Studio
- MSVC
- A GPU that supports Vulkan 1.2
- CMake
- Git (including the git bash)
- GitLFS
### Linux
- make
- gcc compiler/libc that supports C++ 17
- CMake
- Vulkan-Loader and GPU drivers
- A GPU that supports Vulkan 1.2
#### Ubuntu and other binary distros
On Ubuntu and maybe countless other binary distros you are going to need some additional packages. For Ubuntu listed below
```sh
sudo apt-get install x11-xserver-utils libgl1-mesa-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev gcc make g++ libxmu-dev libxi-dev libgl-dev libglu1-mesa-dev libvulkan1 mesa-vulkan-drivers vulkan-utils libvulkan-dev libasound2-dev libflac-dev libogg-dev libtool libvorbis-dev libopus-dev libsndfile1-dev libglew-dev libssl-dev
```
## Install
1. Clone the engine using `git`: `git clone https://github.com/MadLadSquad/UntitledVulkanGameEngine.git --recursive`
2. Rename the folder containing the engine to your project's name
3. Enter the folder where you cloned
4. Run `install.sh`, this will install the necessary files for the game engine but will not compile it. If the script failed, delete the `Projects` folder. Run instructions below:
   - On Windows, git bundles Git Bash which emulates the bash shell found on Linux, so you can run it with `./install` or run `bash install.sh` into CMD
   - On Linux just run it with the terminal by using `./install`
5. Answer the prompts
6. Wait
7. If there is an error read through the error log and go to [Troubleshooting](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BEU%5D-Install-guide/_edit#troubleshooting)

After the install script is finished you can now create your project. To create a project use the same script running instructions below and do the following
1. Run ./create-project.sh
2. Enter your application's name
3. Wait
4. If there was an error read the error log and go to [Troubleshooting](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BEU%5D-Install-guide/_edit#troubleshooting)
## Troubleshooting
Coming soon!