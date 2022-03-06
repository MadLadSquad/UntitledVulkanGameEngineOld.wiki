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
4. Run `autosetup.sh`, if the build fails try to fix the error and run the `clean.sh` script, then run `autosetup.sh` again
   - On Windows use the `Git Bash` since is a Unix shell emulator
   - On Linux just run it with the terminal
5. Enter your project's name
6. Wait
7. If there is an error read through the error log and go to [Troubleshooting](https://github.com/MadLadSquad/UntitledVulkanGameEngine/wiki/%5BEU%5D-Install-guide/_edit#troubleshooting)
## Troubleshooting
Coming soon!