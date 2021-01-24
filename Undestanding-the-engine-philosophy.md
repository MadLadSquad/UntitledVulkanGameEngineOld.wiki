1. We follow the Gentoo philosophy
   - The user compiles every single program used for the engine from source unless it is necessary to use a precompiled binary(OpenGL and Vulkan)
   - This comes from the fact that Madman10K - the maintainer and founder of the project uses Gentoo himself
   - Source packages can also be updated really fast, rather than going to download a precompiled binary you can always git pull and compile the application again
   - This is also why when you make a game in the engine you are taking the engine source with the game, in fact, if you look at your game's build folder you can see that we don't even have an engine library
2. Easy to develop, fast running
   - The engine is written in C++ and is written to strike a balance between efficiency and usability and never sacrificing on both
   - The engine is developed to be simple to develop with easy interfaces to engine functions
   - Performance is key so we are using the latest rendering APIs, Vulkan and OpenGL 4.6
3. Written for making games, not just a tech demo
   - This engine began roots as Madman10K was tired of using conventional game engines such as Unreal which he previously used for over 2 years
   - This engine will and is used by Madman to develop his 3 games - Project Anomaly, Project Spoon, Project Apex
4. Not boring
   - The engine is not designed to be like all other average, made for any game, type of engine
   - This means that new and experimental features such as voxel destruction or Vulkan raytracing could be a thing
5. Fewer dependencies
   - While we do use a lot of dependencies, 14 to be exact, we still try to avoid newly developed libraries since older or mature libraries since they have been maintained for a long time. And we still ain't JavaScript or Python lmao imagine using 1000 dependencies for a hello world