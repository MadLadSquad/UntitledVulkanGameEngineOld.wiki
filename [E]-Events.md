The `UVK::Events` class stores pointers to `Scriptable Objects` for the duration of the current level and is responsible for calling those events when they are needed. 

## Initialization
The class is initialized in the constructor of the `UVK::UVKGlobal` class, from there it's `Scriptable Object` pointer pool stays empty until a level is opened

## Open Level
During the level opening section where all the actors in the file are iterated, the `Actor Set` is also iterated trough with the intention of finding a compatible `Actor`, once one is found it is added to the `Scriptable Object` pointer pool of the `UVK::Events` class. This operation repeats every time a call to open a new level is made

## After the level is opened
After successfully loading the level, the pool of pointers is iterated and for every iteration the begin event is called after that the tick event is called for every other frame until the renderer is closed or a new level is opened

## Clearing
If the renderer is closed or a new level is opened the end events of all `Scriptable Object` pointers are called. After that the entire pool is cleared since those pointers are not needed again
