# The project file
## What is the project file
The uvproj.yaml file is a configuration file used when developing an application inside the UntitledVulkanGameEngine. It is primarily used by the BuildTool which you can learn about [here](). 
## Why do we need it and what do we use it for
As well as generating template gameplay classes for your project the BuildTool creates the so called "generated" files which are your Game.hpp and main.cpp. One of the ways the build tool is able to generate correct files is through this configuration file. This file specifies important things such as what system, what graphics API, what plugins and modules you are using as well as if you are compiling in production(explained further in this document). So you can see it is a very important file.
## Inspection of a typical project file
Your project file may look something like this
```yaml 
name: Game
renderer-subsystem: Legacy
package-type: Windows
version: 1.0.0
engine-version: 1.2.0
production: false
dependency-modules: 
  -engine
  -online-subsystem
  -editor
plugins:
  -untitled-script
```
Let's start by discussing every object here. 
### name
Pretty self explanatory configures your application name
### renderer-subsystem
Defines your rendering API. It can be set to Modern or Legacy, with Modern being Vulkan and Legacy being OpenGL
### version and engine-version
Version identifiers. Can be useful when migrating to a major version which breaks old code(engine-version) or when checking if a uses has an outdated game for example(version)
### production
If set to true the build tool will make a production .exe by packaging the game's assets when you select "generated files" in the BuildTool and will also remove parts of the engine that you are not going to need like the Editor
### dependency-modules (work in progress)
Includes different optional modules in your project
### plugins (work in progress)
Includes plugins into your project 