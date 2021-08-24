## The UVK::Level class
The `UVK::Level` class comprises of  2 distinct code regions
1. The 3 regular gameplay class events
2. The level file handling

## Events
The level contains a pointer to a `Game Mode` class, which contains all other gameplay class types except the level itself, the `GameInstance` and the `Scriptable Objects`. More about the `Game Mode` class and the `Level`'s relationship with it will be explained in the `Game Mode` part.