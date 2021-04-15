# The project file
## What is the project file
The uvproj.yaml file is a configuration file used when developing an application inside the UntitledVulkanGameEngine. It is primarily used by the BuildTool which you can learn about [here](). 
## Why do we need it and what do we use it for
As well as generating and packaging your game for distribution the BuildTool creates the so-called "generated" files. One of the ways, the build tool is able to generate correct files, is through this configuration file. This file specifies important data such as what system, graphics API, plugins and modules you are using, as well as if you are compiling in production(explained further in this document).
## Inspection of a typical project file
Your project file may look something like this
```yaml 
name: Game
startup-level: "lvl.yaml"
startup-level-exists: false
version: 1.0.0
engine-version: 1.0.0
```
## Variables
- name: string for the name of the program, will be used as the executable's name
- startup-level: string for the location of the appliction's startup level
- startup-level-exists: if the boolean is set to false the build tool will generate a level file in the Source folder, if it's set to true it will not generate a level file
- version and engine-version: normal version identifiers