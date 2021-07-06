## Core.hpp
It includes all header you will ever need
## ECS.hpp
Stores the ECS functionality. We have an entire article talking about the ECS
## Actor.hpp
Stores actor functionality which is related to the ECS
## Types.hpp
Stores engine types such as
- String - const char*
- FVector - 3D vector
- FVector2 - 2D vector
- FVector4 - 4D vector
- EntityPool - entt::registry
- Actor - entt::entity
## Defines.hpp
Stores definitions
```cpp
#pragma once
#include <any>
#include "Generated/BuildDef.hpp"

#ifndef __MINGW32__
    #if __has_include(<filesystem>)
        #include <filesystem>
        #define std_filesystem std::filesystem
    #else
        #include <experimental/filesystem>
        #define std_filesystem std::experimental::filesystem
    #endif
#else

#endif

#define ENABLE_FAST_IO(x) std::ios_base::sync_with_stdio(!x)
```
## Utility.hpp
Stores Utility functions such as
- toLower
- toUpper
- sanitizeFilepath
### sanitizeFilepath
It converts Windows style paths to Unix style paths